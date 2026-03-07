<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>UKWL • Appeals</title>

  <style>
    :root{
      --bg:#0f172a;
      --panel:#111827;
      --border:#1f2937;
      --text:#e5e7eb;
      --muted:#9ca3af;
      --accent:#60a5fa;
      --accent2:#93c5fd;
      --danger:#fb7185;
      --ok:#34d399;
      --shadow: 0 10px 30px rgba(0,0,0,.35);
      --radius: 14px;
    }
    *{box-sizing:border-box}
    body{
      margin:0;
      font-family: Arial, Helvetica, sans-serif;
      background: var(--bg);
      color: var(--text);
    }
    .wrap{
      max-width: 980px;
      margin: 0 auto;
      padding: 28px 18px 40px;
    }

    .brand{
      background: var(--panel);
      border: 1px solid var(--border);
      border-radius: var(--radius);
      overflow:hidden;
      box-shadow: var(--shadow);
      margin-bottom: 18px;
    }
    .banner{
      width:100%;
      display:block;
      background:#0b1226;
      max-height: 240px;
      object-fit: cover;
    }
    .brandBar{
      display:flex;
      gap:14px;
      align-items:center;
      padding: 14px 16px;
      border-top: 1px solid var(--border);
    }
    .thumb{
      height:36px;
      width:auto;
      display:block;
      border-radius: 8px;
      border: 1px solid rgba(255,255,255,.08);
      background:#0b1226;
      padding:6px 10px;
    }
    .titleBlock{
      display:flex;
      flex-direction:column;
      gap:2px;
    }
    .titleBlock h1{
      margin:0;
      font-size: 18px;
      color: var(--accent2);
      letter-spacing: .2px;
    }
    .titleBlock p{
      margin:0;
      font-size: 13px;
      color: var(--muted);
    }

    .card{
      background: var(--panel);
      border: 1px solid var(--border);
      border-radius: var(--radius);
      box-shadow: var(--shadow);
      overflow:hidden;
    }
    .cardHead{
      padding: 16px;
      border-bottom: 1px solid var(--border);
      display:flex;
      align-items:center;
      justify-content:space-between;
      gap:12px;
      flex-wrap:wrap;
    }
    .cardHead h2{
      margin:0;
      font-size:16px;
      color: var(--accent);
    }
    .hint{
      color: var(--muted);
      font-size: 12.5px;
    }
    form{
      padding: 16px;
    }
    .grid{
      display:grid;
      grid-template-columns: 1fr 1fr;
      gap: 12px;
    }
    @media (max-width: 720px){
      .grid{grid-template-columns:1fr;}
    }

    label{
      display:block;
      font-size: 12.5px;
      color: var(--muted);
      margin: 0 0 6px;
    }
    input, select, textarea{
      width:100%;
      border-radius: 12px;
      border: 1px solid rgba(255,255,255,.10);
      background: rgba(255,255,255,.04);
      color: var(--text);
      padding: 11px 12px;
      outline:none;
      font-size: 14px;
    }
    input::placeholder, textarea::placeholder{
      color: rgba(229,231,235,.55);
    }
    textarea{
      min-height: 110px;
      resize: vertical;
    }
    .full{ grid-column: 1 / -1; }

    .note{
      padding: 12px 16px 16px;
      color: var(--muted);
      font-size: 12.5px;
      line-height: 1.45;
    }
    .note b{ color: var(--text); }
    .note .pill{
      display:inline-block;
      padding:2px 8px;
      border-radius:999px;
      border:1px solid rgba(255,255,255,.12);
      background: rgba(255,255,255,.06);
      color: var(--text);
      font-weight:700;
      font-size: 12px;
      margin: 0 2px;
    }

    .row{
      display:flex;
      gap:10px;
      flex-wrap:wrap;
      align-items:center;
      justify-content:flex-end;
      padding: 14px 16px;
      border-top: 1px solid var(--border);
      background: rgba(0,0,0,.08);
    }
    button{
      border: 1px solid rgba(255,255,255,.12);
      background: rgba(96,165,250,.18);
      color: var(--text);
      padding: 10px 14px;
      border-radius: 12px;
      cursor:pointer;
      font-weight: bold;
    }
    button:hover{ background: rgba(96,165,250,.26); }
    button.secondary{
      background: rgba(255,255,255,.06);
    }
    button.secondary:hover{ background: rgba(255,255,255,.10); }
    button:disabled{
      opacity:.6;
      cursor:not-allowed;
    }

    .status{
      padding: 12px 16px;
      border-top: 1px solid var(--border);
      display:none;
      font-size: 13.5px;
    }
    .status.ok{ display:block; color: var(--ok); }
    .status.err{ display:block; color: var(--danger); }
  </style>
</head>

<body>
  <div class="wrap">

    <div class="brand">
      <img
        class="banner"
        alt="Westbrook Secondary School banner"
        src="https://media.discordapp.net/attachments/1478937429946925257/1479946762218111099/Screenshot_2026-03-07_203727.png?ex=69ade354&is=69ac91d4&hm=79a3dc82d29d18467826d12db70d6ad6b5b354ecbbed7b09168216083c41a15d&=&format=webp&quality=lossless&width=940&height=360"
      />
      <div class="brandBar">
        <img
          class="thumb"
          alt="School logo"
          src="https://media.discordapp.net/attachments/1478937429946925257/1479946762218111099/Screenshot_2026-03-07_203727.png?ex=69ade354&is=69ac91d4&hm=79a3dc82d29d18467826d12db70d6ad6b5b354ecbbed7b09168216083c41a15d&=&format=webp&quality=lossless&width=470&height=360"
        />
        <div class="titleBlock">
          <h1>WBS | Westbrook Secondary School</h1>
          <p>Appeal Submission Form</p>
        </div>
      </div>
    </div>

    <div class="card">
      <div class="cardHead">
        <h2>Submit an Appeal</h2>
        <div class="hint">Complete all fields, then press <b>Send Appeal</b>.</div>
      </div>

      <form id="appealForm">
        <div class="grid">
          <div>
            <label for="username">Discord username</label>
            <input id="username" name="username" type="text" placeholder="e.g. Name#0001 or Name" required />
          </div>

          <div>
            <label for="discordId">Discord ID</label>
            <input id="discordId" name="discordId" type="text" inputmode="numeric" placeholder="e.g. 123456789012345678" required />
          </div>

          <div>
            <label for="type">Type</label>
            <select id="type" name="type" required>
              <option value="" disabled selected>Select one...</option>
              <option>Ban</option>
              <option>Kick</option>
              <option>Mute</option>
              <option>Warning</option>
              <option>Blacklisted</option>
              <option>Global ban</option>
            </select>
          </div>

          <div>
            <label for="who">Who gave it?</label>
            <input id="who" name="who" type="text" placeholder="Staff member name / tag" required />
          </div>

          <div class="full">
            <label for="reason">Reason for this</label>
            <textarea id="reason" name="reason" placeholder="Explain what happened, why you’re appealing, and any context/evidence." required></textarea>
          </div>
        </div>

        <div class="note">
          <b>Please read before submitting:</b><br>
          • Appeals are <span class="pill">not guaranteed</span> — outcomes depend on the severity and evidence provided.<br>
          • You may submit <span class="pill">one appeal every 2 hours</span>. Each submission pings staff, so repeated spam may lead to further action.
        </div>

        <div class="row">
          <button type="button" class="secondary" id="resetBtn">Clear</button>
          <button type="submit" id="sendBtn">Send Appeal</button>
        </div>

        <div id="statusOk" class="status ok">✅ Appeal sent successfully.</div>
        <div id="statusErr" class="status err">❌ Failed to send. Please try again or contact staff.</div>
      </form>
    </div>
  </div>

  <script>
    // === CONFIG ===
    // IMPORTANT:
    // Do NOT keep a real Discord webhook URL in frontend code.
    // Put it behind your own backend/proxy instead.
    const WEBHOOK_URL = "https://discord.com/api/webhooks/1479947832357158992/d58IEcSFf-2C68Edg7_nDho-sOjj-1A1aCYZI5_Y9Xw6cju-qrKGaO-M8Egs03QDaYHR";
    const PING_ROLE_ID = "1479946861816053901"; // raw role ID only

    const form = document.getElementById("appealForm");
    const sendBtn = document.getElementById("sendBtn");
    const resetBtn = document.getElementById("resetBtn");
    const statusOk = document.getElementById("statusOk");
    const statusErr = document.getElementById("statusErr");

    function showOk(msg){
      statusErr.style.display = "none";
      statusOk.textContent = msg || "✅ Appeal sent successfully.";
      statusOk.style.display = "block";
    }

    function showErr(msg){
      statusOk.style.display = "none";
      statusErr.textContent = msg || "❌ Failed to send. Please try again or contact staff.";
      statusErr.style.display = "block";
    }

    resetBtn.addEventListener("click", () => {
      form.reset();
      statusOk.style.display = "none";
      statusErr.style.display = "none";
    });

    form.addEventListener("submit", async (e) => {
      e.preventDefault();
      statusOk.style.display = "none";
      statusErr.style.display = "none";

      const username = document.getElementById("username").value.trim();
      const discordId = document.getElementById("discordId").value.trim();
      const type = document.getElementById("type").value.trim();
      const reason = document.getElementById("reason").value.trim();
      const who = document.getElementById("who").value.trim();

      if (!/^\d{15,25}$/.test(discordId)) {
        showErr("❌ Discord ID must be numbers only (usually 17–19 digits).");
        return;
      }

      if (!WEBHOOK_URL || WEBHOOK_URL === "PASTE_YOUR_WEBHOOK_URL_HERE") {
        showErr("❌ Webhook URL is not configured.");
        return;
      }

      sendBtn.disabled = true;
      sendBtn.textContent = "Sending...";

      const submittedAt = new Date().toISOString();

      const payload = {
        content: `<@&${PING_ROLE_ID}>`,
        username: "UKWL Appeals",
        allowed_mentions: {
          parse: [],
          roles: [PING_ROLE_ID]
        },
        embeds: [
          {
            title: "New Appeal Submitted",
            description: "A user has submitted an appeal via the website form.",
            color: 6338058,
            fields: [
              { name: "Discord Username", value: username || "N/A", inline: true },
              { name: "Discord ID", value: discordId || "N/A", inline: true },
              { name: "Type", value: type || "N/A", inline: true },
              { name: "Who gave it?", value: who || "N/A", inline: true },
              {
                name: "Reason",
                value: reason
                  ? (reason.length > 1024 ? reason.slice(0, 1021) + "..." : reason)
                  : "N/A",
                inline: false
              }
            ],
            footer: { text: "UKWL • UK West London RP" },
            timestamp: submittedAt
          }
        ]
      };

      try {
        const res = await fetch(WEBHOOK_URL, {
          method: "POST",
          headers: { "Content-Type": "application/json" },
          body: JSON.stringify(payload)
        });

        if (res.ok) {
          showOk("✅ Appeal sent successfully. You may now close this page.");
          form.reset();
        } else {
          const text = await res.text().catch(() => "");
          showErr(`❌ Failed to send (HTTP ${res.status})${text ? `: ${text}` : "."}`);
        }
      } catch (err) {
        showErr("❌ Failed to send (network/CORS error).");
        console.error(err);
      } finally {
        sendBtn.disabled = false;
        sendBtn.textContent = "Send Appeal";
      }
    });
  </script>
</body>
</html>
