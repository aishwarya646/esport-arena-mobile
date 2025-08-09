# esport-arena-mobile
Esportgame
<!doctype html>

<html lang="en">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1,maximum-scale=1,user-scalable=no" />
  <title>Esport Arena Mobile — vs Bot (Medium)</title>
  <script src="https://cdn.jsdelivr.net/npm/phaser@3.60.0/dist/phaser.min.js"></script>
  <style>
    html,body{height:100%;margin:0;background:#081023;color:#fff;font-family:Inter,system-ui,sans-serif}
    #game-container{width:100%;height:100vh;display:flex;align-items:center;justify-content:center;position:relative}
    .ui{position:absolute;z-index:20;}
    .top-left{left:10px;top:10px}
    .top-right{right:10px;top:10px;text-align:right}
    .panel{background:rgba(0,0,0,0.35);padding:8px 12px;border-radius:10px;font-size:13px}/* touch controls */
.touchpad{position:fixed;bottom:16px;left:12px;width:140px;height:140px;border-radius:50%;background:rgba(255,255,255,0.04);z-index:30;display:flex;align-items:center;justify-content:center}
.thumb{width:52px;height:52px;border-radius:50%;background:rgba(255,255,255,0.12);touch-action:none}
.shootbtn{position:fixed;right:16px;bottom:32px;width:92px;height:92px;border-radius:50%;background:linear-gradient(145deg,#ff7b7b,#ff3b3b);display:flex;align-items:center;justify-content:center;font-weight:700;font-size:18px;z-index:30}
.small{font-size:12px;opacity:0.9}
.overlay{position:absolute;left:0;right:0;top:0;bottom:0;display:flex;align-items:center;justify-content:center}
button.primary{background:#0ea5a4;border:none;color:#fff;padding:10px 14px;border-radius:8px}

  </style>
</head>
<body>
  <div id="game-container"></div>
  <div class="ui top-left panel">
    <div>Esport Arena — vs Bot (Medium)</div>
    <div class="small">Tap joystick to move • Tap shoot to fire</div>
  </div>
  <div class="ui top-right panel" id="scoreboard">
    <div>Score: <span id="score">0</span></div>
    <div class="small">Target: <span id="target">5</span></div>
  </div>  <!-- touch controls -->  <div class="touchpad" id="touchpad"><div class="thumb" id="thumb"></div></div>
  <div class="shootbtn" id="shootBtn">SHOOT</div>  <script>
    // Mobile single-player version built with Phaser 3
    // Medium AI: balanced accuracy, evasion, firing rate

    const TARGET_SCORE = 5;
    const config = {
      type: Phaser.AUTO,
      parent: 'game-container',
      width: Math.min(window.innerWidth, 900),
      height: Math.min(window.innerHeight, 700),
      backgroundColor: '#081023',
      physics: { default: 'arcade', arcade: { debug: false } },
      scene: { preload, create, update }
    };

    const game = new Phaser.Game(config);

    let player, bot, bullets, botBullets;
    let score = 0;
    let scoreText, targetText;
    let lastPlayerShoot = 0, lastBotShoot = 0;

    // Touch joystick state
    const joystick = { active:false, startX:0, startY:0, dx:0, dy:0 };

    function preload(){
      // small inline sprites
      this.load.image('player', 'data:image/svg+xml;utf8,<svg xmlns="http://www.w3.org/2000/svg" width="48" height="48"><polygon points="24,4 44,44 24,36 4,44" fill="%23ffd166"/></svg>');
      this.load.image('bot', 'data:image/svg+xml;utf8,<svg xmlns="http://www.w3.org/2000/svg" width="48" height="48"><polygon points="24,4 44,44 24,36 4,44" fill="%2384d2ff"/></svg>');
      this.load.image('bullet', 'data:image/svg+xml;utf8,<svg xmlns="http://www.w3.org/2000/svg" width="10" height="10"><circle cx="5" cy="5" r="5" fill="%23ffffff"/></svg>');
    }

    function create(){
      const w = this.scale.width, h = this.scale.height;

      // player
      player = this.physics.add.sprite(w*0.25, h*0.5, 'player');
      player.setCollideWorldBounds(true);
      player.health = 3;

      // bot
      bot = this.physics.add.sprite(w*0.75, h*0.5, 'bot');
      bot.setCollideWorldBounds(true);
      bot.health = 3;

      // bullets
      bullets = this.physics.add.group();
      botBullets = this.physics.add.group();

      // collisions
      this.physics.add.overlap(bullets, bot, (b, target)=>{ b.destroy(); hitBot(this, target); });
      this.physics.add.overlap(botBullets, player, (b, target)=>{ b.destroy(); hitPlayer(this, target); });

      // UI
      scoreText = document.getElementById('score');
      targetText = document.getElementById('target');
      scoreText.textContent = score;
      targetText.textContent = TARGET_SCORE;

      // touch controls setup
      setupTouchControls(this);

      // restart when target reached
      this.input.keyboard.on('keydown-R', ()=> resetGame(this));
    }

    function update(time){
      const speed = 200;
      // read joystick
      const vx = joystick.dx; const vy = joystick.dy;
      if (Math.abs(vx) > 0.1 || Math.abs(vy) > 0.1) {
        player.setVelocity(vx*speed, vy*speed);
        // rotate slightly to show direction
        player.rotation = Math.atan2(vy, vx);
      } else {
        player.setVelocity(0);
      }

      // Bot AI (medium): combination of pursuit + random dodge
      botAI(this, time);

      // check win
      if (score >= TARGET_SCORE) {
        this.scene.pause();
        showWinOverlay('You win!');
      }
      if (player.health <= 0) {
        this.scene.pause();
        showWinOverlay('Bot wins!');
      }
    }

    // ========== Input / Touch ==========
    function setupTouchControls(scene){
      const pad = document.getElementById('touchpad');
      const thumb = document.getElementById('thumb');
      const shootBtn = document.getElementById('shootBtn');

      const rect = pad.getBoundingClientRect();

      const startJoystick = (x,y) => {
        joystick.active = true;
        joystick.startX = x; joystick.startY = y;
        joystick.dx = 0; joystick.dy = 0;
        thumb.style.transform = `translate(0px,0px)`;
      };
      const moveJoystick = (x,y) => {
        if (!joystick.active) return;
        const max = 48; // thumb range
        let dx = x - joystick.startX; let dy = y - joystick.startY;
        dx = Math.max(-max, Math.min(max, dx)); dy = Math.max(-max, Math.min(max, dy));
        thumb.style.transform = `translate(${dx}px, ${dy}px)`;
        joystick.dx = dx / max; joystick.dy = dy / max;
      };
      const endJoystick = ()=>{ joystick.active=false; joystick.dx=0; joystick.dy=0; thumb.style.transform = `translate(0px,0px)`; };

      // pointer events for joystick
      pad.addEventListener('pointerdown', (e)=>{ startJoystick(e.clientX, e.clientY); pad.setPointerCapture(e.pointerId); });
      pad.addEventListener('pointermove', (e)=>{ moveJoystick(e.clientX, e.clientY); });
      pad.addEventListener('pointerup', (e)=>{ endJoystick(); pad.releasePointerCapture(e.pointerId); });
      pad.addEventListener('pointercancel', endJoystick);

      // shoot button
      shootBtn.addEventListener('pointerdown', ()=>{ playerShoot(scene); });
      // also make a small on-screen tap to respawn if paused
    }

    function playerShoot(scene){
      const now = Date.now();
      if (now - lastPlayerShoot < 260) return; // fire rate
      lastPlayerShoot = now;
      const b = scene.physics.add.image(player.x, player.y, 'bullet');
      bullets.add(b);
      // shoot towards bot position
      const angle = Phaser.Math.Angle.Between(player.x, player.y, bot.x, bot.y);
      const s = 420;
      b.setVelocity(Math.cos(angle)*s, Math.sin(angle)*s);
      b.setCollideWorldBounds(true);
      b.body.onWorldBounds = true;
      b.body.world.on('worldbounds', function(body){ if(body.gameObject===b) b.destroy(); });
    }

    // ========== Bot AI ==========
    function botAI(scene, time){
      // Parameters for 'medium' difficulty
      const pursueSpeed = 160;        // base pursuit speed
      const dodgeSpeed = 240;         // speed when dodging
      const fireInterval = 800;      // average ms between shots
      const dodgeChance = 0.35;      // chance to dodge when player fires

      // Simple state: pursue player but try to keep some distance and perform occasional dodges
      const angleToPlayer = Phaser.Math.Angle.Between(bot.x, bot.y, player.x, player.y);
      const dist = Phaser.Math.Distance.Between(bot.x, bot.y, player.x, player.y);

      // Movement: prefer to circle around when too close, otherwise move toward
      if (dist > 200) {
        // move directly toward player
        bot.body.setVelocity(Math.cos(angleToPlayer)*pursueSpeed, Math.sin(angleToPlayer)*pursueSpeed);
      } else if (dist > 120) {
        // strafing / circling behavior
        const strafeAngle = angleToPlayer + Math.PI/2 * (Math.sin(time/400) > 0 ? 1 : -1);
        bot.body.setVelocity(Math.cos(strafeAngle)*pursueSpeed, Math.sin(strafeAngle)*pursueSpeed);
      } else {
        // if very close, back off
        const awayAngle = angleToPlayer + Math.PI;
        bot.body.setVelocity(Math.cos(awayAngle)*dodgeSpeed, Math.sin(awayAngle)*dodgeSpeed);
      }

      // occasional random jitter
      if (Math.random() < 0.02) {
        bot.body.velocity.x += (Math.random()-0.5)*120;
        bot.body.velocity.y += (Math.random()-0.5)*120;
      }

      // Shooting: variable timing, better aim at medium
      const now = Date.now();
      const adaptiveInterval = fireInterval + (dist/3); // longer when far
      if (now - lastBotShoot > adaptiveInterval*(0.6 + Math.random()*0.8)) {
        // aim with small inaccuracy
        let aimAngle = Phaser.Math.Angle.Between(bot.x, bot.y, player.x + (Math.random()-0.5)*30, player.y + (Math.random()-0.5)*30);
        const b = scene.physics.add.image(bot.x, bot.y, 'bullet');
        botBullets.add(b);
        b.setVelocity(Math.cos(aimAngle)*420, Math.sin(aimAngle)*420);
        b.setCollideWorldBounds(true);
        b.body.onWorldBounds = true;
        b.body.world.on('worldbounds', function(body){ if(body.gameObject===b) b.destroy(); });
        lastBotShoot = now;
      }
    }

    function hitBot(scene, botSprite){
      bot.health -= 1;
      flash(scene, botSprite);
      if (bot.health <= 0) {
        score += 1;
        scoreText.textContent = score;
        // respawn bot with full health and small delay
        scene.time.delayedCall(600, ()=>{ bot.setPosition(scene.scale.width*0.75, scene.scale.height*0.5); bot.health = 3; });
      }
    }

    function hitPlayer(scene, playerSprite){
      playerSprite.health -= 1;
      flash(scene, playerSprite);
      if (playerSprite.health <= 0) {
        // game over handled in update loop
      }
    }

    function flash(scene, s){
      const orig = s.alpha;
      scene.tweens.add({ targets:s, alpha:0.2, duration:80, yoyo:true, repeat:2, onComplete:()=>s.alpha=orig });
    }

    function resetGame(scene){
      score = 0; scoreText.textContent = score; player.health = 3; bot.health = 3; scene.scene.resume();
      // clear bullets
      bullets.clear(true,true); botBullets.clear(true,true);
      removeOverlay();
    }

    // ========== Overlays ==========
    function showWinOverlay(text){
      if (document.getElementById('overlay')) return;
      const o = document.createElement('div'); o.id='overlay'; o.className='overlay';
      o.innerHTML = `<div style="background:rgba(0,0,0,0.85);padding:24px;border-radius:12px;text-align:center"><h2 style="margin:0 0 10px 0">${text}</h2><div style="margin-bottom:12px">Press Play to try again</div><button id='playBtn' class='primary'>Play</button></div>`;
      document.body.appendChild(o);
      document.getElementById('playBtn').addEventListener('click', ()=>{ resetGame(game.scene.scenes[0]); });
    }
    function removeOverlay(){ const o=document.getElementById('overlay'); if(o) o.remove(); }

    // Prevent default scrolling when interacting
    document.body.addEventListener('touchmove', function(e){ if (e.target.closest('#touchpad') || e.target.closest('#shootBtn')) e.preventDefault(); }, { passive:false });

  </script></body>
</html>
