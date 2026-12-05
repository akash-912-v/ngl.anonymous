from pathlib import Path
import zipfile, textwrap

out = Path("/mnt/data/anonymous_qa_website")
out.mkdir(exist_ok=True)

html = r'''<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Anonymous Q&A — @nitanp</title>
<style>
  *{box-sizing:border-box}
  :root{font-family:Arial,Helvetica,sans-serif;color:#fff}
  body{margin:0;min-height:100vh;background:linear-gradient(112deg,#f20b79 0%,#f33b55 48%,#ff6a00 100%);display:flex;justify-content:center}
  .app{width:min(100%,480px);min-height:100svh;padding:clamp(24px,6vh,58px) 22px 34px;display:flex;flex-direction:column}
  .screen{display:none;flex:1;flex-direction:column}
  .screen.active{display:flex}
  .message-card{overflow:hidden;border-radius:34px;background:#f79a9d;box-shadow:0 8px 22px #9a174422;margin-top:clamp(32px,8vh,70px)}
  .profile{height:100px;background:#fff;color:#111;display:flex;align-items:center;gap:16px;padding:18px 26px}
  .avatar{width:66px;height:66px;border-radius:50%;display:grid;place-items:center;flex:none;background:linear-gradient(145deg,#d7d0c2,#f5eee0);color:#51483e;font-weight:800;font-size:24px;border:2px solid #eee}
  .profile strong{font-size:18px;display:block;margin-bottom:4px}
  .profile span{font-size:17px;font-weight:700}
  .message-area{position:relative;min-height:238px;background:linear-gradient(135deg,#f7a2a5,#f38c92);padding:20px}
  textarea{width:100%;height:175px;resize:none;border:0;outline:0;background:transparent;color:#fff;font:18px/1.4 Arial, sans-serif}
  textarea::placeholder{color:#fff9}
  .dice{position:absolute;right:25px;bottom:24px;width:58px;height:58px;border:0;border-radius:50%;background:#ffffff45;font-size:24px;cursor:pointer}
  .privacy{text-align:center;font-size:17px;margin:19px 0 22px}
  .pill{width:100%;border:0;border-radius:999px;background:#000;color:#fff;font-weight:800;font-size:20px;min-height:98px;box-shadow:0 8px 13px #8e1b2738;cursor:pointer}
  .pill:active{transform:translateY(1px)}
  .social-proof{text-align:center;font-size:18px;font-weight:700;margin-top:auto;margin-bottom:22px}
  .footer{text-align:center;color:#ffffffa8;font-size:15px;margin-top:30px}
  .footer a{color:inherit;text-decoration:none;margin:0 8px}
  .success{align-items:center;text-align:center;padding-top:clamp(54px,12vh,110px)}
  .back{align-self:flex-start;border:0;background:transparent;color:#fff;font-size:44px;line-height:1;cursor:pointer;padding:0 8px}
  .check-circle{width:236px;height:236px;border-radius:50%;background:#fff;display:grid;place-items:center;margin:10px auto 28px}
  .check{color:#f02b66;font-size:150px;font-weight:800;line-height:1;transform:translateY(-8px)}
  .success h1{font-size:42px;margin:0 0 8px}
  .success .count{font-size:30px;line-height:1.25;margin:0 0 56px;color:#fff}
  .success .pill{min-height:100px}
  .again{color:#fff;font-size:21px;font-weight:700;text-decoration:underline;margin-top:30px;cursor:pointer}
  .notice{font-size:14px;opacity:.8;text-align:center;margin-top:14px;min-height:18px}
  @media(max-height:720px){.message-card{margin-top:18px}.message-area{min-height:190px}.pill{min-height:76px}.success{padding-top:28px}.check-circle{width:175px;height:175px}.check{font-size:112px}.success .count{margin-bottom:32px}}
</style>
</head>
<body>
<main class="app">
  <section class="screen active" id="compose">
    <div class="message-card">
      <header class="profile">
        <div class="avatar" aria-label="Profile avatar">N</div>
        <div><strong>@nitanp</strong><span>send me anonymous messages!</span></div>
      </header>
      <div class="message-area">
        <textarea id="message" maxlength="500" aria-label="Anonymous message" placeholder="Write an anonymous message..."></textarea>
        <button class="dice" id="dice" aria-label="Add a random message">🎲</button>
      </div>
    </div>
    <div class="privacy">🔒 anonymous q&amp;a</div>
    <button class="pill" id="send">Send!</button>
    <div class="notice" id="notice" aria-live="polite"></div>
    <div class="social-proof">👇 307 friends just tapped the button 👇</div>
    <button class="pill" type="button" id="own">Get your own messages!</button>
    <footer class="footer"><a href="#terms" id="terms">Terms</a><a href="#privacy" id="privacy">Privacy</a></footer>
  </section>

  <section class="screen success" id="success">
    <button class="back" id="back" aria-label="Go back">‹</button>
    <div class="check-circle"><div class="check">✓</div></div>
    <h1>Sent!</h1>
    <p class="count">👇 271 friends just tapped the button 👇</p>
    <button class="pill" id="own2">Get your own messages!</button>
    <a class="again" id="again">Send another message</a>
  </section>
</main>
<script>
  const compose=document.getElementById('compose'), success=document.getElementById('success');
  const message=document.getElementById('message'), notice=document.getElementById('notice');
  function show(screen){compose.classList.toggle('active',screen==='compose');success.classList.toggle('active',screen==='success');}
  document.getElementById('send').addEventListener('click',()=>{
    if(!message.value.trim()){notice.textContent='Please write a message first.';message.focus();return;}
    notice.textContent='';
    // Demo interaction: no message is transmitted or stored by this standalone page.
    show('success');
  });
  document.getElementById('back').addEventListener('click',()=>show('compose'));
  document.getElementById('again').addEventListener('click',()=>{message.value='';notice.textContent='';show('compose');});
  document.getElementById('dice').addEventListener('click',()=>{
    const ideas=['What is one thing you have always wanted to tell me?','What was your first impression of me?','Ask me anything anonymously!','What is your favourite memory with me?'];
    message.value=ideas[Math.floor(Math.random()*ideas.length)];
    message.focus();
  });
  function own(){notice.textContent='This is a demo page. Add your own signup link to enable account creation.';}
  document.getElementById('own').addEventListener('click',own);
  document.getElementById('own2').addEventListener('click',()=>{show('compose');own();});
  document.getElementById('terms').addEventListener('click',e=>{e.preventDefault();alert('Demo terms: This standalone prototype does not send or store messages.');});
  document.getElementById('privacy').addEventListener('click',e=>{e.preventDefault();alert('Privacy: Messages are not transmitted or stored by this demo.');});
</script>
</body>
</html>'''

(out / "index.html").write_text(html, encoding="utf-8")
readme = """# Anonymous Q&A demo — @nitanp

Open `index.html` in a browser to view the two-screen mobile-friendly prototype.

## Included
- Pink-to-orange gradient design
- Anonymous message compose screen
- Dice button with sample prompts
- Send action and success screen
- Back and send-another navigation
- Terms and Privacy demo notices

## Important
This is a front-end demo only. It does not transmit, receive, or store messages, and the friend counts are display text. To make it public and shareable, upload the folder to a static hosting service such as GitHub Pages, Netlify, or Cloudflare Pages. You will then receive a public URL to share.
"""
(out / "README.txt").write_text(readme, encoding="utf-8")
zip_path = Path("/mnt/data/anonymous_qa_website.zip")
with zipfile.ZipFile(zip_path, "w", zipfile.ZIP_DEFLATED) as z:
    for p in out.iterdir():
        z.write(p, arcname=f"anonymous_qa_website/{p.name}")
print(f"Created: {out/'index.html'}")
print(f"Created: {zip_path}")
