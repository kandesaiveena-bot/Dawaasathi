# Dawaasathi
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Sahaay (CareVoice)</title>
  <style>
    :root {
      --bg: #F8FAFC;
      --text: #0F172A;
      --surface: #FFFFFF;
      --border: #CBD5E1;
      --primary: #1D4ED8;
      --primary-hover: #1E40AF;
      --danger: #B91C1C;
      --danger-bg: #FEF2F2;
      --success: #15803D;
      --success-bg: #F0FDF4;
    }

    * {
      box-sizing: border-box;
    }

    body {
      margin: 0;
      font-family: system-ui, -apple-system, Segoe UI, Roboto, sans-serif;
      background-color: var(--bg);
      color: var(--text);
      font-size: 22px;
      line-height: 1.45;
    }

    .top-bar {
      display: flex;
      flex-wrap: wrap;
      justify-content: space-between;
      align-items: center;
      gap: 16px;
      padding: 16px 24px;
      background: var(--surface);
      border-bottom: 3px solid var(--border);
    }

    .brand {
      font-size: 26px;
      font-weight: 800;
    }

    .role-toggle {
      display: flex;
      gap: 12px;
    }

    button {
      min-height: 64px;
      padding: 14px 24px;
      font-size: 22px;
      font-weight: 700;
      border-radius: 14px;
      border: 2px solid var(--text);
      cursor: pointer;
    }

    .btn-role.active {
      background: var(--text);
      color: var(--surface);
    }

    .btn-role:not(.active) {
      background: var(--surface);
      color: var(--text);
    }

    .container {
      max-width: 900px;
      margin: 0 auto;
      padding: 28px 20px 60px;
    }

    .hidden {
      display: none !important;
    }

    /* Elder View */
    .elder-controls {
      display: flex;
      flex-direction: column;
      align-items: center;
      gap: 24px;
      text-align: center;
    }

    select {
      min-height: 64px;
      font-size: 22px;
      padding: 12px 18px;
      border-radius: 12px;
      border: 2px solid var(--text);
      background: var(--surface);
      color: var(--text);
      font-weight: 600;
    }

    .mic-btn {
      width: 100%;
      max-width: 440px;
      min-height: 140px;
      font-size: 28px;
      background: var(--primary);
      color: #FFFFFF;
      border: 3px solid var(--text);
      border-radius: 24px;
    }

    .mic-btn:hover {
      background: var(--primary-hover);
    }

    .mic-btn.listening {
      background: var(--danger);
    }

    .sos-btn {
      width: 100%;
      max-width: 440px;
      min-height: 76px;
      font-size: 24px;
      background: var(--danger);
      color: #FFFFFF;
      border: 3px solid var(--text);
    }

    .confirmation-card {
      width: 100%;
      background: var(--surface);
      border: 3px solid var(--text);
      border-radius: 20px;
      padding: 24px;
      text-align: left;
    }

    .confirmation-card.logged {
      background: var(--success-bg);
      border-color: var(--success);
    }

    /* Caregiver View */
    .sos-banner {
      background: var(--danger-bg);
      border: 3px solid var(--danger);
      color: var(--danger);
      padding: 20px;
      border-radius: 16px;
      margin-bottom: 24px;
      font-weight: 800;
    }

    .log-list {
      display: flex;
      flex-direction: column;
      gap: 16px;
    }

    .log-item {
      background: var(--surface);
      border: 2px solid var(--border);
      border-radius: 14px;
      padding: 18px 20px;
      font-size: 20px;
    }

    .log-meta {
      font-size: 17px;
      color: #334155;
      margin-top: 6px;
    }
  </style>
</head>
<body>
  <header class="top-bar">
    <div class="brand">Sahaay · CareVoice</div>
    <div class="role-toggle" role="group" aria-label="Switch Role">
      <button id="elderRoleBtn" class="btn-role active" onclick="setRole('elder')">Elder View</button>
      <button id="caregiverRoleBtn" class="btn-role" onclick="setRole('caregiver')">Caregiver View</button>
    </div>
  </header>

  <main class="container">
    <!-- ELDER VIEW -->
    <section id="elderView" class="elder-controls">
      <label for="langSelect">
        Language / भाषा / భాష / மொழி:
        <select id="langSelect">
          <option value="en-IN">English</option>
          <option value="hi-IN">हिन्दी (Hindi)</option>
          <option value="te-IN">తెలుగు (Telugu)</option>
          <option value="ta-IN">தமிழ் (Tamil)</option>
        </select>
      </label>

      <button id="micBtn" class="mic-btn" onclick="toggleVoiceInput()">
        🎤 Tap &amp; Speak
      </button>

      <div id="elderCard" class="confirmation-card">
        <strong>Ready to listen</strong>
        <p id="elderStatus">Tap the microphone button and say what medicine you took or how you feel.</p>
      </div>

      <button class="sos-btn" onclick="triggerSOS()">
        🚨 Emergency SOS
      </button>
    </section>

    <!-- CAREGIVER VIEW -->
    <section id="caregiverView" class="hidden">
      <div id="sosBanner" class="sos-banner hidden">
        🚨 EMERGENCY SOS TRIGGERED — Check on your parent immediately!
        <div style="margin-top: 12px;">
          <button onclick="clearSOS()" style="min-height: 64px; font-size: 20px; background: #FFFFFF; color: var(--danger);">
            Acknowledge Alert
          </button>
        </div>
      </div>

      <h2>Real-Time Activity &amp; Symptom Log</h2>
      <div id="logList" class="log-list">
        <div class="log-item">
          <strong>Morning Blue Pill (Medication Logged)</strong>
          <div class="log-meta">08:15 AM · Voice (English)</div>
        </div>
      </div>
    </section>
  </main>

  <script>
    const state = {
      role: 'elder',
      sosActive: false,
      logs: [
        {
          title: 'Morning Blue Pill (Medication Logged)',
          detail: '08:15 AM · Sample entry'
        }
      ]
    };

    function setRole(role) {
      state.role = role;
      document.getElementById('elderView').classList.toggle('hidden', role !== 'elder');
      document.getElementById('caregiverView').classList.toggle('hidden', role !== 'caregiver');
      document.getElementById('elderRoleBtn').classList.toggle('active', role === 'elder');
      document.getElementById('caregiverRoleBtn').classList.toggle('active', role === 'caregiver');
      renderLogs();
      renderSOS();
    }

    function speak(text, lang) {
      if (!('speechSynthesis' in window)) return;
      window.speechSynthesis.cancel();
      const utterance = new SpeechSynthesisUtterance(text);
      utterance.lang = lang;
      window.speechSynthesis.speak(utterance);
    }

    function recordEntry(transcript, lang) {
      const now = new Date().toLocaleTimeString([], { hour: '2-digit', minute: '2-digit' });
      const lower = transcript.toLowerCase();
      const isSymptom =
        lower.includes('dizzy') ||
        lower.includes('pain') ||
        lower.includes('headache') ||
        lower.includes('fever') ||
        lower.includes('चक्कर') ||
        lower.includes('కళ్ళు తిరుగు') ||
        lower.includes('தலைச்சுற்றல்');

      const category = isSymptom ? 'Symptom Reported' : 'Medication / Health Note';
      const entry = {
        title: `${category}: "${transcript}"`,
        detail: `${now} · Language: ${lang}`
      };

      state.logs.unshift(entry);
      renderLogs();

      const card = document.getElementById('elderCard');
      card.classList.add('logged');
      const confirmText = `Logged: ${transcript}`;
      card.innerHTML = `<strong>✅ Confirmed</strong><p id="elderStatus">${confirmText}</p>`;
      speak(confirmText, lang);
    }

    function toggleVoiceInput() {
      const lang = document.getElementById('langSelect').value;
      const SpeechRecognition = window.SpeechRecognition || window.webkitSpeechRecognition;
      const micBtn = document.getElementById('micBtn');

      if (!SpeechRecognition) {
        const fallbackSample = 'I took my morning blue pill';
        recordEntry(fallbackSample, lang);
        return;
      }

      const recognition = new SpeechRecognition();
      recognition.lang = lang;
      recognition.interimResults = false;

      micBtn.classList.add('listening');
      micBtn.textContent = '🛑 Listening...';

      recognition.onresult = (event) => {
        const transcript = event.results[0][0].transcript;
        recordEntry(transcript, lang);
      };

      recognition.onerror = () => {
        const fallbackSample = 'I feel dizzy today';
        recordEntry(fallbackSample, lang);
      };

      recognition.onend = () => {
        micBtn.classList.remove('listening');
        micBtn.textContent = '🎤 Tap & Speak';
      };

      recognition.start();
    }

    function triggerSOS() {
      state.sosActive = true;
      const now = new Date().toLocaleTimeString([], { hour: '2-digit', minute: '2-digit' });
      state.logs.unshift({
        title: '🚨 EMERGENCY SOS ALERT',
        detail: `${now} · Triggered from Elder View`
      });
      renderLogs();
      renderSOS();
      const card = document.getElementById('elderCard');
      card.classList.add('logged');
      card.innerHTML = `<strong>🚨 SOS Sent</strong><p>Caregiver has been alerted.</p>`;
      speak('Emergency SOS sent to caregiver.', document.getElementById('langSelect').value);
    }

    function clearSOS() {
      state.sosActive = false;
      renderSOS();
    }

    function renderSOS() {
      document.getElementById('sosBanner').classList.toggle('hidden', !state.sosActive);
    }

    function renderLogs() {
      const list = document.getElementById('logList');
      list.innerHTML = state.logs
        .map(
          (item) => `
            <div class="log-item">
              <strong>${item.title}</strong>
              <div class="log-meta">${item.detail}</div>
            </div>
          `
        )
        .join('');
    }
  </script>
</body>
</html>
