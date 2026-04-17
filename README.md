# index.h
小恐龍遊戲
<!DOCTYPE html>
<html lang="zh-TW">
<head>
    <meta charset="UTF-8">
    <title>Dino Evolution Pro</title>
    <style>
        body { margin: 0; background: #1a1a1a; display: flex; justify-content: center; align-items: center; height: 100vh; overflow: hidden; color: white; font-family: 'Segoe UI', sans-serif; }
        #game-container { position: relative; box-shadow: 0 20px 50px rgba(0,0,0,0.5); background: #87CEEB; }
        canvas { display: block; }
        .hud { position: absolute; top: 15px; left: 20px; pointer-events: none; }
        .score { font-size: 32px; font-family: 'Courier New', monospace; font-weight: bold; color: #535353; }
        .loading { position: absolute; width: 100%; height: 100%; background: #1a1a1a; display: flex; justify-content: center; align-items: center; z-index: 10; transition: 0.5s; }
    </style>
</head>
<body>

<div id="game-container">
    <div id="loading" class="loading">資源載入中...</div>
    <div class="hud">
        <div id="score" class="score">00000</div>
        <div id="status" style="color: #535353; font-size: 12px;">STATUS: INITIAL</div>
    </div>
    <canvas id="gameCanvas"></canvas>
</div>

<script>
/**
 * 資源定義 - 這裡整合了你的 123.png
 */
const Assets = {
    images: {},
    manifest: {
        dino: 'assets/123.png',        // 你的恐龍圖片
        cactus: 'assets/cactus.png',   // 障礙物
        ground: 'assets/ground.png',   // 地面
        cloud: 'assets/cloud.png'      // 視差雲朵
    },
    async load() {
        const loads = Object.entries(this.manifest).map(([key, src]) => {
            return new Promise(resolve => {
                const img = new Image();
                img.src = src;
                img.onload = () => { this.images[key] = img; resolve(true); };
                img.onerror = () => { console.log(`Fallback: ${key}`); resolve(false); };
            });
        });
        return Promise.all(loads);
    }
};

/**
 * 視差層管理器
 */
class Layer {
    constructor(img, speedRatio, y) {
        this.img = img;
        this.speedRatio = speedRatio;
        this.y = y;
        this.x = 0;
    }
    update(dt, gameSpeed) {
        this.x -= gameSpeed * this.speedRatio * dt;
        if (this.x <= -800) this.x = 0;
    }
    draw(ctx) {
        if (this.img) {
            ctx.drawImage(this.img, this.x, this.y, 800, this.img.height);
            ctx.drawImage(this.img, this.x + 800, this.y, 800, this.img.height);
        }
    }
}

/**
 * 恐龍物件 - 專業狀態機與圖片切割
 */
class Dino {
    constructor() {
        this.x = 50;
        this.w = 64; this.h = 64;
        this.baseY = 190 - this.h;
        this.y = this.baseY;
        this.dy = 0;
        this.gravity = 2400;
        this.jumpForce = -850;
        this.isGrounded = true;
        this.state = 'NORMAL';
        this.frame = 0;
        this.animTimer = 0;
    }

    jump() {
        if (this.isGrounded) {
            this.dy = this.jumpForce;
            this.isGrounded = false;
        }
    }

    update(dt, score) {
        // 物理
        this.dy += this.gravity * dt;
        this.y += this.dy * dt;
        if (this.y > this.baseY) {
            this.y = this.baseY;
            this.dy = 0;
            this.isGrounded = true;
        }

        // 進化邏輯
        if (score >= 500) {
            this.state = 'TRICERATOPS'; // 三角龍
            this.w = 80; // 體型變大
        } else if (score >= 200) {
            this.state = 'SMALL_DINO'; // 進化小恐龍
        }

        // 動畫幀切換 (0.1s/幀)
        this.animTimer += dt;
        if (this.animTimer > 0.1) {
            this.frame = (this.frame + 1) % 2;
            this.animTimer = 0;
        }
    }

    draw(ctx) {
        const img = Assets.images.dino;
        if (img) {
            // 專業切割 123.png (假設單格 100x100)
            let sx = this.frame * 100;
            let sy = (this.state === 'TRICERATOPS') ? 100 : 0;
            ctx.drawImage(img, sx, sy, 100, 100, this.x, this.y, this.w, this.h);
        } else {
            // Debug 色塊
            ctx.fillStyle = this.state === 'TRICERATOPS' ? '#2a9d8f' : '#535353';
            ctx.fillRect(this.x, this.y, this.w, this.h);
        }
    }
}

/**
 * 遊戲主引擎
 */
class Engine {
    constructor() {
        this.canvas = document.getElementById('gameCanvas');
        this.ctx = this.canvas.getContext('2d');
        this.canvas.width = 800; this.canvas.height = 250;
        
        this.score = 0;
        this.gameSpeed = 400;
        this.isGameOver = false;
        this.lastTime = performance.now();
        
        this.dino = new Dino();
        this.obstacles = [];
        this.layers = [
            new Layer(Assets.images.cloud, 0.2, 30),  // 遠景雲朵 (慢)
            new Layer(Assets.images.ground, 1.0, 190) // 地面 (快)
        ];
        this.spawnTimer = 0;

        this.initInput();
        requestAnimationFrame(t => this.loop(t));
    }

    initInput() {
        const action = () => { if(this.isGameOver) location.reload(); else this.dino.jump(); };
        window.addEventListener('keydown', e => { if(e.code === 'Space') action(); });
        this.canvas.addEventListener('touchstart', action);
    }

    update(dt) {
        this.score += dt * 10;
        // 分數越高速度越快 (非線性增加)
        this.gameSpeed = 400 + Math.pow(this.score, 0.6) * 5;

        this.layers.forEach(l => l.update(dt, this.gameSpeed));
        this.dino.update(dt, this.score);

        // 障礙物生成與變速邏輯
        this.spawnTimer += dt;
        if (this.spawnTimer > 1.5 * (400 / this.gameSpeed)) {
            const obsSpeed = this.gameSpeed * (0.8 + Math.random() * 0.4); // 每個障礙物速度隨機
            this.obstacles.push({ x: 800, w: 30, h: 40, speed: obsSpeed });
            this.spawnTimer = 0;
        }

        this.obstacles.forEach((obs, i) => {
            obs.x -= obs.speed * dt;
            // AABB 碰撞偵測 (帶有內縮)
            if (this.checkCollision(this.dino, obs)) this.isGameOver = true;
            if (obs.x < -100) this.obstacles.splice(i, 1);
        });

        document.getElementById('score').innerText = Math.floor(this.score).toString().padStart(5, '0');
        document.getElementById('status').innerText = `STATUS: ${this.dino.state} | SPEED: ${Math.floor(this.gameSpeed)}`;
    }

    checkCollision(d, o) {
        const p = 8; // Hitbox padding
        return d.x+p < o.x+o.w-p && d.x+d.w-p > o.x+p && d.y+p < 190 && d.y+d.h-p > 190-o.h+p;
    }

    draw() {
        this.ctx.clearRect(0, 0, 800, 250);
        this.layers.forEach(l => l.draw(this.ctx));
        this.dino.draw(this.ctx);
        this.obstacles.forEach(o => {
            if (Assets.images.cactus) {
                this.ctx.drawImage(Assets.images.cactus, o.x, 190-o.h, o.w, o.h);
            } else {
                this.ctx.fillStyle = '#ff4d4d';
                this.ctx.fillRect(obs.x, 190-obs.h, obs.w, obs.h);
            }
        });

        if (this.isGameOver) {
            this.ctx.fillStyle = 'rgba(0,0,0,0.7)';
            this.ctx.fillRect(0,0,800,250);
            this.ctx.fillStyle = 'white';
            this.ctx.textAlign = 'center';
            this.ctx.font = '24px Arial';
            this.ctx.fillText("GAME OVER - PRESS SPACE", 400, 125);
        }
    }

    loop(t) {
        const dt = (t - this.lastTime) / 1000;
        this.lastTime = t;
        if (!this.isGameOver) {
            this.update(dt);
            this.draw();
            requestAnimationFrame(t => this.loop(t));
        }
    }
}

// 啟動流程
Assets.load().then(() => {
    document.getElementById('loading').style.display = 'none';
    new Engine();
});
</script>
</body>
</html>
