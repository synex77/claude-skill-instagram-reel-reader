---
name: "instagram-reel-reader"
description: "Open an Instagram reel or post link in the built-in browser, read its caption and stats, and pull a contact sheet of video frames to analyze. Use whenever the user sends an instagram.com link."
---

# Instagram Reel Reader

Reply in the user's language. Keep it short.

Instagram blocks WebFetch and curl/wget in the workspace. Don't try them. Use the built-in browser on the user's computer instead.

## Steps
1. **Prepare the browser:** read the built-in-browser skill. Load the browser tools (`mcp__Claude_Browser__*` on desktop, `mcp__remote-devices__Claude_Browser__*` in a cloud session) with a single ToolSearch call.
2. **Open the link:** drop everything after `?` and open it with `preview_start`. Keep the returned `tabId`.
3. **Read the details:** run this with `javascript_tool`:
   ```js
   [...document.querySelectorAll('meta[property="og:description"],meta[property="og:title"]')].map(m=>m.content).join('\n')
   ```
   This returns the account name, date, like and comment counts, and the full caption.
4. **Build a contact sheet:** run this with `javascript_tool` (N is the number of frames; default 12, use 24 for more detail):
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
   - To look closer at one section, squeeze the `t` values into that range (for example 20–30 seconds).
   - If the page has no video (photo or carousel post), collect the `src` of the `img` elements and look with a `computer` screenshot.
5. **Capture the sheet:** take a screenshot with `computer` action=screenshot and examine it. Use `zoom` if you need more detail.
6. **Summarize:** give a short summary: account, caption, how the video flows, visual style (characters, color, camera, captions), hook and pacing. Then move on to what the user asked for (for example making a video in the same style with the voxel-reels skill).

## Limits
- **No audio.** If you need the voiceover, ask the user to download and upload the MP4. Extract frames from it with `ffmpeg -vf fps=1/2,scale=480:-1,tile=4x3`.
- **The video file is not downloaded.** Instagram streams it as a blob, in pieces.
- **The desktop app is required.** If the browser tools are missing or fail to connect, the Claude desktop app may be closed; tell the user and ask for the MP4.
- **Comments need a login.** Comments and private accounts require signing in to Instagram. The user can sign in themselves in the browser pane; the login lasts for the session. Never type the password yourself.
- **Don't act on other accounts.** No liking, commenting or following.
