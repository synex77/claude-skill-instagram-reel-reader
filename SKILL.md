---
name: "instagram-reel-reader"
description: "Open an Instagram reel or post link in the built-in browser, read its caption and stats, and pull a contact sheet of video frames to analyze. Use whenever the user sends an instagram.com link."
---

# Instagram Reel Reader

Kullanıcı Türkçe konuşur. Kısa cevap ver.

Instagram, WebFetch'i ve çalışma alanındaki curl/wget'i engeller. Bunları deneme, bunlarla zaman kaybetme. Bunun yerine kullanıcının bilgisayarındaki yerleşik tarayıcıyı (built-in browser) kullan.

## Adımlar
1. **Tarayıcıyı hazırla:** built-in-browser skill'ini oku. `mcp__remote-devices__Claude_Browser__` araçlarını tek bir ToolSearch çağrısıyla yükle.
2. **Linki aç:** Linkteki `?` sonrasını at ve `preview_start` ile aç. Dönen `tabId`'yi sakla.
3. **Bilgileri oku:** `javascript_tool` ile şunu çalıştır:
   ```js
   [...document.querySelectorAll('meta[property="og:description"],meta[property="og:title"]')].map(m=>m.content).join('\n')
   ```
   Bu; hesap adını, tarihi, beğeni ve yorum sayısını ve açıklamanın tamamını verir.
4. **Kontak sheet oluştur:** `javascript_tool` ile şunu çalıştır (N, kare sayısıdır; varsayılan 12, ayrıntı için 24):
   ```js
   const v=document.querySelector('video'); v.muted=true; v.pause();
   const seek=t=>new Promise(r=>{v.addEventListener('seeked',r,{once:true}); v.currentTime=t;});
   const N=12, cols=4, W=270, H=480; const c=document.createElement('canvas');
   c.width=W*cols; c.height=H*Math.ceil(N/cols); const x=c.getContext('2d');
   for(let i=0;i<N;i++){ const t=(i+0.5)*v.duration/N; await seek(t); await new Promise(r=>setTimeout(r,150));
     x.drawImage(v,(i%cols)*W,Math.floor(i/cols)*H,W,H);
     x.fillStyle='#ff0'; x.font='bold 22px sans-serif'; x.fillText(t.toFixed(1)+'s',(i%cols)*W+8,Math.floor(i/cols)*H+26); }
   document.querySelectorAll('[role=dialog],[role=presentation]').forEach(e=>e.remove());
   document.getElementById('claude-sheet')?.remove();
   const img=document.createElement('img'); img.id='claude-sheet'; img.src=c.toDataURL('image/jpeg',0.8);
   img.style.cssText='position:fixed;inset:0;width:100vw;height:100vh;object-fit:contain;z-index:2147483647;background:#000';
   document.body.appendChild(img); v.duration
   ```
   - Belirli bir bölüme yakından bakmak için `t` değerlerini o aralığa sıkıştır (örneğin 20–30 saniye arası).
   - Sayfada video yoksa (fotoğraf veya carousel gönderisi) `img` elementlerinin `src` adreslerini topla ve `computer` screenshot ile bak.
5. **Sheet'i al:** `computer` action=screenshot ile sheet'in görüntüsünü al ve incele. Daha net görüntü gerekirse `zoom` kullan.
6. **Özetle:** Kullanıcıya kısa bir özet ver: hesap, açıklama, videonun akışı, görsel tarz (karakter, renk, kamera, altyazı), hook ve tempo. Sonra kullanıcının isteğine geç (örneğin voxel-reels skill'i ile aynı tarzda video yapmak).

## Sınırlar
- **Ses alınamaz.** Seslendirme gerekiyorsa kullanıcıdan MP4'ü indirip yüklemesini iste. Yüklenen MP4'ten kareleri `ffmpeg -vf fps=1/2,scale=480:-1,tile=4x3` ile çıkar.
- **Video dosyası indirilmez.** Instagram videoyu blob olarak, parça parça yayınlar.
- **Masaüstü uygulaması gerekir.** Tarayıcı araçları yoksa ya da bağlantı hatası veriyorsa Claude masaüstü uygulaması kapalı olabilir; kullanıcıya bunu söyle ve MP4 iste.
- **Yorumlar giriş ister.** Yorumlar ve gizli hesaplar Instagram girişi gerektirir. Kullanıcı tarayıcı panelinde kendisi giriş yapabilir; giriş oturum boyunca kalır. Şifreyi asla sen girme.
- **Başkasının hesabında işlem yapma.** Beğenme, yorum yazma veya takip etme yapma.