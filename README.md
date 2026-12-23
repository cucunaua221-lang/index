<!DOCTYPE html>
<html lang="id">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>TENJO.LINK — Portal Working Order & Tim Teknisi</title>
<style>
  * { box-sizing: border-box; margin: 0; padding: 0; font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Arial, sans-serif; }
  body { background-color: #f3f4f6; color: #1f2937; min-height: 100vh; display: flex; flex-direction: column; align-items: center; justify-content: center; padding: 16px; }
  .login-container { width: 100%; max-width: 420px; background: #ffffff; border-radius: 12px; box-shadow: 0 4px 16px rgba(0,0,0,0.08); padding: 32px 26px; }
  .login-logo-wrap { text-align: center; margin-bottom: 8px; }
  .login-sub { text-align: center; font-size: 13px; color: #6b7280; margin-bottom: 22px; }
  .form-group { margin-bottom: 14px; }
  .form-group label { display: block; font-size: 13px; font-weight: 600; color: #374151; margin-bottom: 6px; }
  .form-group input[type="text"], .form-group input[type="password"] { width: 100%; padding: 10px 12px; border: 1px solid #d1d5db; border-radius: 6px; font-size: 14px; outline: none; background: #fff; }
  .form-group input:focus { border-color: #0284c7; }
  .remember-row { display: flex; align-items: center; font-size: 13px; color: #4b5563; margin-bottom: 18px; gap: 7px; }
  .btn-primary { width: 100%; background-color: #0f172a; color: #ffffff; border: none; border-radius: 6px; padding: 11px 16px; font-size: 14px; font-weight: 600; cursor: pointer; }
  .btn-primary:hover { background-color: #1e293b; }
  .error-box { display: none; background: #fee2e2; color: #b91c1c; font-size: 13px; padding: 10px 12px; border-radius: 6px; margin-bottom: 14px; border: 1px solid #fecaca; }

  .app-container { display: none; width: 100%; max-width: 1120px; }
  .topbar { background: #ffffff; border: 1px solid #e5e7eb; border-radius: 8px; padding: 12px 18px; margin-bottom: 16px; display: flex; justify-content: space-between; align-items: center; flex-wrap: wrap; gap: 10px; }
  .user-badge { display: flex; align-items: center; gap: 10px; flex-wrap: wrap; }
  .role-pill { font-size: 11px; font-weight: 700; padding: 3px 9px; border-radius: 999px; text-transform: uppercase; }
  .role-admin { background: #dbeafe; color: #1d4ed8; }
  .role-tech { background: #dcfce7; color: #15803d; }
  .cloud-pill { font-size: 11px; font-weight: 700; padding: 3px 9px; border-radius: 999px; }
  .cloud-on { background: #dcfce7; color: #15803d; }
  .cloud-off { background: #fef3c7; color: #b45309; }
  .nav-tabs { display: flex; gap: 8px; flex-wrap: wrap; }
  .tab-btn { padding: 8px 13px; border-radius: 6px; font-size: 13px; font-weight: 600; border: 1px solid #d1d5db; background: #ffffff; color: #374151; cursor: pointer; }
  .tab-btn.active { background: #0f172a; color: #ffffff; border-color: #0f172a; }
  .btn-logout { padding: 8px 13px; border-radius: 6px; font-size: 13px; font-weight: 600; border: 1px solid #fecaca; background: #fef2f2; color: #dc2626; cursor: pointer; }

  .card { background: #ffffff; border-radius: 8px; box-shadow: 0 2px 10px rgba(0,0,0,0.05); border: 1px solid #e5e7eb; overflow: hidden; margin-bottom: 18px; }
  .card-header { display: flex; justify-content: space-between; align-items: center; padding: 16px 22px; border-bottom: 1px solid #e5e7eb; flex-wrap: wrap; gap: 10px; }
  .card-header h2 { font-size: 18px; font-weight: 600; color: #1f2937; }
  .card-body { padding: 22px; }
  .wo-actions { display: flex; gap: 8px; flex-wrap: wrap; }
  .btn-sm { padding: 7px 12px; border-radius: 6px; font-size: 12.5px; font-weight: 600; border: 1px solid #d1d5db; background: #ffffff; color: #374151; cursor: pointer; }
  .btn-sm:hover { background: #f9fafb; }
  .btn-green { background: #16a34a; color: #fff; border-color: #16a34a; }
  .btn-blue { background: #0284c7; color: #fff; border-color: #0284c7; }
  .btn-danger { background: #dc2626; color: #fff; border-color: #dc2626; }

  .wo-top-meta { display: flex; flex-direction: column; gap: 12px; margin-bottom: 20px; background: #f9fafb; padding: 14px 16px; border-radius: 6px; border: 1px solid #e5e7eb; }
  .wo-number-row { display: flex; align-items: center; justify-content: space-between; flex-wrap: wrap; gap: 10px; }
  .wo-number-input { font-size: 16px; font-weight: 700; color: #111827; border: 1px solid #d1d5db; background: #ffffff; padding: 6px 10px; border-radius: 5px; width: 200px; }
  .wo-number-input:disabled { background: #e5e7eb; color: #374151; border-color: transparent; }

  .tag-checkbox-list { display: flex; flex-wrap: wrap; gap: 8px; }
  .tech-check-chip { display: inline-flex; align-items: center; gap: 6px; background: #ffffff; border: 1px solid #d1d5db; padding: 6px 11px; border-radius: 6px; font-size: 12.5px; font-weight: 600; color: #374151; cursor: pointer; }
  .tech-check-chip.checked { background: #e0f2fe; border-color: #0284c7; color: #0369a1; }
  .tag-pills-wrap { display: flex; flex-wrap: wrap; gap: 6px; align-items: center; }
  .tag-pill { display: inline-block; background: #e0f2fe; color: #0369a1; border: 1px solid #bae6fd; font-weight: 700; font-size: 11.5px; padding: 3px 9px; border-radius: 999px; }

  /* Grid 2 Kolom */
  .wo-columns { display: grid; grid-template-columns: 1fr 1fr; column-gap: 34px; row-gap: 14px; align-items: start; }
  .wo-col { display: flex; flex-direction: column; gap: 14px; }
  .field-row { display: grid; grid-template-columns: 150px 14px 1fr; align-items: center; }
  .field-label { font-size: 12.5px; font-weight: 700; color: #1f2937; text-transform: uppercase; }
  .field-colon { font-size: 13px; font-weight: 700; }
  .field-input, .field-select { width: 100%; background-color: #e5e7eb; border: 1px solid transparent; border-radius: 4px; padding: 9px 12px; font-size: 13.5px; color: #1f2937; outline: none; }
  .field-input:focus, .field-select:focus { background-color: #f9fafb; border-color: #0284c7; }
  .field-input[readonly], .field-select:disabled { background-color: #e5e7eb; color: #374151; cursor: default; }

  /* Foto KTP PSB */
  .ktp-section { margin-top: 20px; padding-top: 16px; border-top: 1px solid #e5e7eb; }
  .ktp-section label { display: block; font-size: 13px; font-weight: 700; color: #374151; margin-bottom: 8px; }
  .ktp-preview-box { margin-top: 10px; max-width: 480px; min-height: 140px; border: 1px dashed #cbd5e1; border-radius: 6px; background: #f8fafc; display: flex; align-items: center; justify-content: center; overflow: hidden; padding: 8px; }
  .ktp-preview-box img { max-width: 100%; max-height: 280px; border-radius: 4px; object-fit: contain; }

  /* Catatan Teknisi */
  .tech-note-box { margin-top: 20px; padding: 16px; background: #f0fdf4; border: 1px solid #bbf7d0; border-radius: 8px; }
  .tech-note-box h3 { font-size: 14px; font-weight: 700; color: #166534; margin-bottom: 10px; }
  .tech-note-grid { display: grid; grid-template-columns: 220px 1fr; gap: 12px; }
  .tech-note-input { width: 100%; padding: 9px 12px; border: 1px solid #86efac; border-radius: 6px; font-size: 13.5px; background: #ffffff; }

  .readonly-banner { display: none; background: #e0f2fe; border: 1px solid #bae6fd; color: #0369a1; font-size: 12.5px; padding: 10px 14px; border-radius: 6px; margin-bottom: 16px; }
  .table-wrap { overflow-x: auto; }
  table { width: 100%; border-collapse: collapse; font-size: 13px; }
  th, td { padding: 10px 12px; border-bottom: 1px solid #e5e7eb; text-align: left; vertical-align: middle; }
  th { background: #f9fafb; font-weight: 700; color: #374151; }
  .status-badge { padding: 3px 8px; border-radius: 4px; font-size: 11.5px; font-weight: 700; display: inline-block; }
  .st-open { background: #fef3c7; color: #b45309; }
  .st-done { background: #dcfce7; color: #15803d; }
  .type-psb { background: #e0f2fe; color: #0369a1; }
  .type-mnt { background: #f3e8ff; color: #7e22ce; }
  .reg-grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(190px, 1fr)); gap: 12px; margin-bottom: 14px; }
  .toast { position: fixed; bottom: 20px; right: 20px; background: #0f172a; color: #ffffff; padding: 10px 16px; border-radius: 6px; font-size: 13px; opacity: 0; pointer-events: none; transition: opacity 0.25s; z-index: 999; }
  .toast.show { opacity: 1; }
  @media (max-width: 820px) { .wo-columns, .tech-note-grid { grid-template-columns: 1fr; } .field-row { grid-template-columns: 130px 12px 1fr; } }
</style>
</head>
<body>

  <!-- HALAMAN LOGIN -->
  <div id="loginView" class="login-container">
    <div class="login-logo-wrap">
      <svg width="210" height="115" viewBox="0 0 260 145" xmlns="http://w3.org">
        <!-- Ikon Pixel Biru & Hijau Logo Tenjo -->
        <rect x="115" y="6" width="18" height="18" fill="#00a8e8"/>
        <rect x="97" y="24" width="18" height="18" fill="#00a8e8"/>
        <rect x="115" y="24" width="18" height="18" fill="#00a8e8"/>
        <rect x="97" y="42" width="18" height="18" fill="#00a8e8"/>
        <rect x="133" y="24" width="18" height="18" fill="#84cc16"/>
        <rect x="133" y="42" width="18" height="18" fill="#84cc16"/>
        <rect x="115" y="42" width="18" height="18" fill="#84cc16"/>
        <rect x="133" y="60" width="18" height="18" fill="#84cc16"/>
        <!-- Teks tenjo & Tagline -->
        <text x="130" y="114" text-anchor="middle" fill="#091540" font-size="40" font-weight="900" letter-spacing="-1">tenjo</text>
        <text x="130" y="133" text-anchor="middle" fill="#00a8e8" font-size="10.5" font-weight="700" letter-spacing="1.4">INTERNET SERVICE PROVIDER</text>
      </svg>
    </div>
    <div class="login-sub">Portal Working Order & Tim Teknisi</div>

    <div id="loginError" class="error-box">Username atau password salah!</div>

    <form id="loginForm">
      <div class="form-group">
        <label for="loginUser">Username</label>
        <input type="text" id="loginUser" placeholder="Masukkan username Anda" required>
      </div>
      <div class="form-group">
        <label for="loginPass">Password</label>
        <input type="password" id="loginPass" placeholder="Masukkan password Anda" required>
      </div>
      <div class="remember-row">
        <input type="checkbox" id="remember" checked>
        <label for="remember">Ingat sesi di perangkat ini</label>
      </div>
      <button type="submit" class="btn-primary">Log in</button>
    </form>
  </div>

  <!-- HALAMAN UTAMA -->
  <div id="appView" class="app-container">
    <div class="topbar">
      <div class="user-badge">
        <strong style="color:#091540;font-size:15px;">TENJO.LINK</strong>
        <span id="currentUserName" style="font-size:13px;color:#374151;"></span>
        <span id="currentUserRole" class="role-pill"></span>
        <span id="cloudStatusBadge" class="cloud-pill cloud-off">● Menghubungkan...</span>
      </div>

      <div class="nav-tabs">
        <button type="button" class="tab-btn active" id="tabBtnWO" onclick="switchTab('wo')">Working Order</button>
        <button type="button" class="tab-btn" id="tabBtnTickets" onclick="switchTab('tickets')">Daftar Tugas (<span id="ticketCount">0</span>)</button>
        <button type="button" class="tab-btn" id="tabBtnHistory" onclick="switchTab('history')">Histori Selesai (<span id="historyCount">0</span>)</button>
        <button type="button" class="tab-btn" id="tabBtnTeknisi" onclick="switchTab('teknisi')" style="display:none;">Registrasi Teknisi</button>
        <button type="button" class="btn-sm" onclick="syncFromFirebase(true)">↻ Refresh</button>
        <button type="button" class="btn-logout" onclick="logout()">Keluar</button>
      </div>
    </div>

    <!-- TAB 1: WORKING ORDER (MAINTENANCE & PSB) -->
    <div id="sectionWO" class="card">
      <div class="card-header">
        <h2>Working Order</h2>
        <div class="wo-actions">
          <button type="button" class="btn-sm admin-only" onclick="generateNewWO('MAINTENANCE')">+ WO Maintenance</button>
          <button type="button" class="btn-sm btn-blue admin-only" onclick="generateNewWO('PSB')">+ WO PSB Baru</button>
          <button type="button" class="btn-sm btn-green admin-only" onclick="saveTicket()">Simpan & Tag Petugas</button>
          <button type="button" class="btn-sm btn-danger admin-only" onclick="deleteCurrentTicket()">Hapus WO</button>

          <button type="button" class="btn-sm btn-green tech-only" id="btnCompleteCurrentWO" onclick="completeCurrentTicket()" style="display:none;">✓ Tandai WO Selesai</button>
          <button type="button" class="btn-sm" onclick="copyWhatsApp()">Salin ke WA</button>
        </div>
      </div>

      <div class="card-body">
        <div id="techReadonlyBanner" class="readonly-banner">
          Mode Petugas Lapangan: Silakan isi <strong>Hasil Redaman OPM</strong> & <strong>Catatan Teknis</strong> sebelum menekan tombol <strong>✓ Tandai WO Selesai</strong>.
        </div>

        <div class="wo-top-meta">
          <div class="wo-number-row">
            <div style="display:flex;align-items:center;gap:8px;">
              <input type="text" id="woNumber" class="wo-number-input" value="#WO1604248724">
            </div>
            <div id="woStatusIndicator"></div>
          </div>

          <div>
            <strong style="font-size:12.5px;color:#374151;display:block;margin-bottom:6px;">Tag Petugas Lapangan (Bisa pilih lebih dari 1 teknisi):</strong>
            <div id="assignedTechCheckboxes" class="tag-checkbox-list admin-only"></div>
            <div id="assignedTechReadonlyWrap" class="tag-pills-wrap" style="display:none;"></div>
          </div>
        </div>

        <!-- TATA LETAK DUA KOLOM -->
        <div class="wo-columns">
          <!-- KOLOM KIRI -->
          <div class="wo-col">
            <div class="field-row mnt-only-field">
              <div class="field-label">ID PELANGGAN</div>
              <div class="field-colon">:</div>
              <input type="text" id="idPelanggan" class="field-input wo-editable" value="575803272">
            </div>

            <div class="field-row mnt-only-field">
              <div class="field-label">NO. INTERNET</div>
              <div class="field-colon">:</div>
              <input type="text" id="noInternet" class="field-input wo-editable" value="PWR0411039@tenjolink.id">
            </div>

            <div class="field-row">
              <div class="field-label">JENIS WO</div>
              <div class="field-colon">:</div>
              <select id="jenisWo" class="field-select wo-editable" onchange="toggleWoMode()">
                <option value="PSB">PSB</option>
                <option value="MAINTENANCE">MAINTENANCE</option>
              </select>
            </div>

            <div class="field-row mnt-only-field">
              <div class="field-label">KETERANGAN</div>
              <div class="field-colon">:</div>
              <input type="text" id="keterangan" class="field-input wo-editable" value="">
            </div>

            <div class="field-row mnt-only-field">
              <div class="field-label">ODP</div>
              <div class="field-colon">:</div>
              <input type="text" id="odp" class="field-input wo-editable" value="">
            </div>

            <div class="field-row">
              <div class="field-label">PEMBUATAN WO</div>
              <div class="field-colon">:</div>
              <input type="text" id="pembuatanWo" class="field-input wo-editable" value="Selasa, 16 April 2024">
            </div>

            <div class="field-row">
              <div class="field-label">SELESAI WO</div>
              <div class="field-colon">:</div>
              <input type="text" id="selesaiWo" class="field-input wo-editable" value="-">
            </div>
          </div>

          <!-- KOLOM KANAN -->
          <div class="wo-col">
            <div class="field-row">
              <div class="field-label">NAMA PELANGGAN</div>
              <div class="field-colon">:</div>
              <input type="text" id="namaPelanggan" class="field-input wo-editable" value="M. Nayar bin ibnu hasan">
            </div>

            <div class="field-row">
              <div class="field-label">ALAMAT</div>
              <div class="field-colon">:</div>
              <input type="text" id="alamat" class="field-input wo-editable" value="Jl raya foresta tretes warung sate">
            </div>

            <div class="field-row">
              <div class="field-label">KOORDINAT</div>
              <div class="field-colon">:</div>
              <input type="text" id="koordinat" class="field-input wo-editable" value="https://goo.gl">
            </div>

            <div class="field-row">
              <div class="field-label">NO. HANDPHONE</div>
              <div class="field-colon">:</div>
              <input type="text" id="noHp" class="field-input wo-editable" value="085257934054">
            </div>

            <div class="field-row">
              <div class="field-label">PAKET</div>
              <div class="field-colon">:</div>
              <input type="text" id="paket" class="field-input wo-editable" value="Paket 165rb">
            </div>
          </div>
        </div>

        <!-- BAGIAN FOTO KTP (KHUSUS PSB) -->
        <div id="ktpSection" class="ktp-section">
          <label for="ktpFileInput">Foto KTP</label>
          <input type="file" id="ktpFileInput" class="admin-only" accept="image/*" onchange="handleKtpUpload(event)">
          <div class="ktp-preview-box" id="ktpPreviewBox">
            <span style="font-size:12.5px;color:#94a3b8;">Belum ada Foto KTP diunggah</span>
          </div>
        </div>

        <!-- LAPORAN TEKNISI & REDAMAN -->
        <div class="tech-note-box">
          <h3>Laporan Penyelesaian Teknisi & Hasil Pengukuran Redaman</h3>
          <div class="tech-note-grid">
            <div>
              <label style="display:block;font-size:12px;font-weight:700;color:#166534;margin-bottom:4px;">Hasil Redaman OPM (dBm)</label>
              <input type="text" id="hasilRedaman" class="tech-note-input" placeholder="Contoh: -19.5 dBm">
            </div>
            <div>
              <label style="display:block;font-size:12px;font-weight:700;color:#166534;margin-bottom:4px;">Catatan Teknis / Hasil Pemasangan</label>
              <input type="text" id="catatanTeknisi" class="tech-note-input" placeholder="Contoh: Tarik kabel dropcore 80m dari ODP 04, redaman -19.2 dBm, ONT aktif">
            </div>
          </div>
        </div>
      </div>
    </div>

    <!-- TAB 2: DAFTAR TUGAS -->
    <div id="sectionTickets" class="card" style="display:none;">
      <div class="card-header">
        <h2>Daftar Tugas Lapangan (PSB & Maintenance)</h2>
        <span style="font-size:12.5px;color:#6b7280;">Tersinkron otomatis via Cloud Firebase</span>
      </div>
      <div class="card-body">
        <div class="table-wrap">
          <table>
            <thead>
              <tr>
                <th>No. WO & Jenis</th>
                <th>Pelanggan</th>
                <th>Alamat / ODP</th>
                <th>Tag Petugas</th>
                <th>Status</th>
                <th>Aksi</th>
              </tr>
            </thead>
            <tbody id="ticketTableBody"></tbody>
          </table>
        </div>
      </div>
    </div>

    <!-- TAB 3: HISTORI SELESAI -->
    <div id="sectionHistory" class="card" style="display:none;">
      <div class="card-header">
        <h2>Histori Penyelesaian Working Order</h2>
        <span style="font-size:12.5px;color:#6b7280;">Arsip tugas PSB & Maintenance yang telah selesai</span>
      </div>
      <div class="card-body">
        <div class="table-wrap">
          <table>
            <thead>
              <tr>
                <th>No. WO & Jenis</th>
                <th>Pelanggan</th>
                <th>Redaman & Catatan Teknisi</th>
                <th>Petugas</th>
                <th>Selesai Oleh & Waktu</th>
                <th>Aksi</th>
              </tr>
            </thead>
            <tbody id="historyTableBody"></tbody>
          </table>
        </div>
      </div>
    </div>

    <!-- TAB 4: REGISTRASI TEKNISI (KHUSUS ADMIN) -->
    <div id="sectionTeknisi" class="card" style="display:none;">
      <div class="card-header">
        <h2>Registrasi & Manajemen Akun Teknisi</h2>
        <span style="font-size:12.5px;color:#6b7280;">Akun otomatis sinkron ke seluruh HP teknisi</span>
      </div>
      <div class="card-body">
        <form id="registerTechForm">
          <div class="reg-grid">
            <div class="form-group">
              <label>Nama Lengkap Teknisi</label>
              <input type="text" id="regNama" placeholder="Contoh: Budi Santoso" required>
            </div>
            <div class="form-group">
              <label>Username Login</label>
              <input type="text" id="regUser" placeholder="Contoh: budi.tek" required>
            </div>
            <div class="form-group">
              <label>Password</label>
              <input type="text" id="regPass" placeholder="Minimal 4 karakter" required>
            </div>
            <div class="form-group">
              <label>Area Tugas</label>
              <input type="text" id="regArea" placeholder="Contoh: Area Tenjo" required>
            </div>
          </div>
          <button type="submit" class="btn-sm btn-blue">+ Daftarkan Teknisi Baru</button>
        </form>

        <div class="table-wrap" style="margin-top:20px;">
          <table>
            <thead>
              <tr>
                <th>Nama Teknisi</th>
                <th>Username</th>
                <th>Password</th>
                <th>Area</th>
                <th>Role</th>
                <th>Aksi</th>
              </tr>
            </thead>
            <tbody id="userTableBody"></tbody>
          </table>
        </div>
      </div>
    </div>
  </div>

  <div id="toast" class="toast">Berhasil!</div>

<script>
  const FIREBASE_URL = "https://firebasedatabase.app";
  const STORAGE_USERS = 'tenjolink_fb_users';
  const STORAGE_TICKETS = 'tenjolink_fb_tickets';
  const STORAGE_SESSION = 'tenjolink_fb_session';

  const defaultUsers = [
    { id: 'u1', nama: 'Administrator NOC', username: 'admin', password: 'admin123', area: 'Pusat', role: 'admin' },
    { id: 'u2', nama: 'Teknisi Lapangan 1', username: 'teknisi1', password: '123456', area: 'Area Tenjo', role: 'teknisi' },
    { id: 'u3', nama: 'Teknisi Lapangan 2', username: 'teknisi2', password: '123456', area: 'Area Tenjo', role: 'teknisi' }
  ];

  let users = JSON.parse(localStorage.getItem(STORAGE_USERS)) || defaultUsers;
  let tickets = JSON.parse(localStorage.getItem(STORAGE_TICKETS)) || [
    {
      woNumber: '#WO1604248724',
      jenisWo: 'PSB',
      idPelanggan: '',
      noInternet: '',
      namaPelanggan: 'M. Nayar bin ibnu hasan',
      alamat: 'Jl raya foresta tretes warung sate',
      koordinat: 'https://goo.gl',
      keterangan: '',
      noHp: '085257934054',
      odp: '',
      paket: 'Paket 165rb',
      pembuatanWo: 'Selasa, 16 April 2024',
      selesaiWo: '-',
      fotoKtp: '',
      assignedTo: ['teknisi1'],
      hasilRedaman: '',
      catatanTeknisi: '',
      completedBy: '',
      completedAt: '',
      status: 'Proses'
    }
  ];

  let currentUser = null;
  let currentKtpBase64 = '';

  function isAdmin() {
    return currentUser && currentUser.role === 'admin';
  }

  function setCloudBadge(online, text) {
    const badge = document.getElementById('cloudStatusBadge');
    badge.className = 'cloud-pill ' + (online ? 'cloud-on' : 'cloud-off');
    badge.textContent = text;
  }

  async function syncFromFirebase(notify = false) {
    try {
      const res = await fetch(`${FIREBASE_URL}/tenjolinkData.json`);
      if (!res.ok) throw new Error('HTTP ' + res.status);
      const data = await res.json();
      if (data) {
        if (Array.isArray(data.users) && data.users.length > 0) {
          users = data.users;
          localStorage.setItem(STORAGE_USERS, JSON.stringify(users));
        }
        if (Array.isArray(data.tickets)) {
          tickets = data.tickets;
          localStorage.setItem(STORAGE_TICKETS, JSON.stringify(tickets));
        }
      } else {
        await pushToFirebase();
      }
      setCloudBadge(true, '● Cloud Firebase Aktif');
      if (currentUser) {
        renderUserTable();
        renderTicketTable();
        renderHistoryTable();
      }
      if (notify) showToast('Data tersinkron dengan Cloud Firebase!');
    } catch (err) {
      setCloudBadge(false, '● Gagal Terhubung ke Firebase');
      if (notify) showToast('Gagal terhubung ke Firebase.');
    }
  }

  async function pushToFirebase() {
    localStorage.setItem(STORAGE_USERS, JSON.stringify(users));
    localStorage.setItem(STORAGE_TICKETS, JSON.stringify(tickets));
    try {
      const res = await fetch(`${FIREBASE_URL}/tenjolinkData.json`, {
        method: 'PUT',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify({ users, tickets, updatedAt: new Date().toISOString() })
      });
      if (!res.ok) throw new Error('HTTP ' + res.status);
      setCloudBadge(true, '● Cloud Firebase Aktif');
    } catch (err) {
      setCloudBadge(false, '● Gagal Simpan ke Cloud');
    }
  }

  function toggleWoMode() {
    const jenis = document.getElementById('jenisWo').value;
    const isPsb = jenis === 'PSB';
    document.querySelectorAll('.mnt-only-field').forEach(el => {
      el.style.display = isPsb ? 'none' : 'grid';
    });
    document.getElementById('ktpSection').style.display = isPsb ? 'block' : 'none';
  }

  function handleKtpUpload(event) {
    const file = event.target.files[0];
    if (!file) return;
    const reader = new FileReader();
    reader.onload = function(e) {
      const img = new Image();
      img.onload = function() {
        const canvas = document.createElement('canvas');
        const maxW = 720;
        const scale = img.width > maxW ? maxW / img.width : 1;
        canvas.width = img.width * scale;
        canvas.height = img.height * scale;
        canvas.getContext('2d').drawImage(img, 0, 0, canvas.width, canvas.height);
        currentKtpBase64 = canvas.toDataURL('image/jpeg', 0.72);
        renderKtpPreview(currentKtpBase64);
      };
      img.src = e.target.result;
    };
    reader.readAsDataURL(file);
  }

  function renderKtpPreview(src) {
    const box = document.getElementById('ktpPreviewBox');
    if (src) {
      box.innerHTML = `<img src="${src}" alt="Foto KTP Pelanggan">`;
    } else {
      box.innerHTML = `<span style="font-size:12.5px;color:#94a3b8;">Belum ada Foto KTP diunggah</span>`;
    }
  }

  document.getElementById('loginForm').addEventListener('submit', async function(e) {
    e.preventDefault();
    await syncFromFirebase(false);
    const u = document.getElementById('loginUser').value.trim().toLowerCase();
    const p = document.getElementById('loginPass').value.trim();
    const found = users.find(acc => acc.username.toLowerCase() === u && acc.password === p);

    if (!found) {
      document.getElementById('loginError').style.display = 'block';
      return;
    }

    document.getElementById('loginError').style.display = 'none';
    currentUser = found;
    if (document.getElementById('remember').checked) {
      localStorage.setItem(STORAGE_SESSION, JSON.stringify(found));
    }
    enterApp();
  });

  function applyRolePermissions() {
    const admin = isAdmin();
    document.querySelectorAll('.admin-only').forEach(el => {
      el.style.display = admin ? '' : 'none';
    });
    document.querySelectorAll('.tech-only').forEach(el => {
      el.style.display = admin ? 'none' : 'inline-block';
    });

    document.getElementById('woNumber').disabled = !admin;
    document.getElementById('jenisWo').disabled = !admin;
    document.querySelectorAll('.wo-editable').forEach(inp => {
      inp.readOnly = !admin;
    });

    const checkBoxWrap = document.getElementById('assignedTechCheckboxes');
    const roTechWrap = document.getElementById('assignedTechReadonlyWrap');
    if (admin) {
      checkBoxWrap.style.display = 'flex';
      roTechWrap.style.display = 'none';
      document.getElementById('techReadonlyBanner').style.display = 'none';
      document.getElementById('tabBtnTeknisi').style.display = 'inline-block';
    } else {
      checkBoxWrap.style.display = 'none';
      roTechWrap.style.display = 'flex';
      document.getElementById('techReadonlyBanner').style.display = 'block';
      document.getElementById('tabBtnTeknisi').style.display = 'none';
    }
  }

  function enterApp() {
    document.getElementById('loginView').style.display = 'none';
    document.getElementById('appView').style.display = 'block';
    document.getElementById('currentUserName').textContent = `${currentUser.nama} (${currentUser.username})`;

    const rolePill = document.getElementById('currentUserRole');
    rolePill.textContent = isAdmin() ? 'ADMIN' : 'TEKNISI';
    rolePill.className = 'role-pill ' + (isAdmin() ? 'role-admin' : 'role-tech');

    applyRolePermissions();
    renderTechCheckboxes(['teknisi1']);
    renderTicketTable();
    renderHistoryTable();
    renderUserTable();

    if (!isAdmin()) {
      const myTickets = tickets.filter(t => Array.isArray(t.assignedTo) && t.assignedTo.includes(currentUser.username));
      if (myTickets.length > 0) loadTicket(myTickets[0].woNumber);
      else switchTab('tickets');
    } else if (tickets.length > 0) {
      loadTicket(tickets[0].woNumber);
    } else {
      toggleWoMode();
    }
  }

  function logout() {
    currentUser = null;
    localStorage.removeItem(STORAGE_SESSION);
    document.getElementById('appView').style.display = 'none';
    document.getElementById('loginView').style.display = 'block';
    document.getElementById('loginPass').value = '';
  }

  function switchTab(tab) {
    if (tab === 'teknisi' && !isAdmin()) return;
    document.getElementById('sectionWO').style.display = tab === 'wo' ? 'block' : 'none';
    document.getElementById('sectionTickets').style.display = tab === 'tickets' ? 'block' : 'none';
    document.getElementById('sectionHistory').style.display = tab === 'history' ? 'block' : 'none';
    document.getElementById('sectionTeknisi').style.display = tab === 'teknisi' ? 'block' : 'none';

    document.getElementById('tabBtnWO').classList.toggle('active', tab === 'wo');
    document.getElementById('tabBtnTickets').classList.toggle('active', tab === 'tickets');
    document.getElementById('tabBtnHistory').classList.toggle('active', tab === 'history');
    document.getElementById('tabBtnTeknisi').classList.toggle('active', tab === 'teknisi');
  }

  document.getElementById('registerTechForm').addEventListener('submit', async function(e) {
    e.preventDefault();
    if (!isAdmin()) return;
    const nama = document.getElementById('regNama').value.trim();
    const username = document.getElementById('regUser').value.trim().toLowerCase();
    const password = document.getElementById('regPass').value.trim();
    const area = document.getElementById('regArea').value.trim();

    if (users.some(u => u.username.toLowerCase() === username)) {
      showToast('Username sudah dipakai!');
      return;
    }
    users.push({ id: 'u' + Date.now(), nama, username, password, area, role: 'teknisi' });
    await pushToFirebase();
    renderUserTable();
    renderTechCheckboxes(getSelectedTechUsernames());
    e.target.reset();
    showToast(`Akun "${nama}" tersimpan ke Cloud!`);
  });

  async function deleteUser(username) {
    if (!isAdmin() || username === 'admin') return;
    if (!confirm(`Hapus akun teknisi @${username}?`)) return;
    users = users.filter(u => u.username !== username);
    await pushToFirebase();
    renderUserTable();
    renderTechCheckboxes(getSelectedTechUsernames());
    showToast('Akun teknisi dihapus.');
  }

  function renderUserTable() {
    const tbody = document.getElementById('userTableBody');
    tbody.innerHTML = '';
    users.forEach(u => {
      const tr = document.createElement('tr');
      tr.innerHTML = `
        <td><strong>${u.nama}</strong></td>
        <td><code>${u.username}</code></td>
        <td><code>${u.password}</code></td>
        <td>${u.area}</td>
        <td>${u.role.toUpperCase()}</td>
        <td>${u.username !== 'admin' ? `<button class="btn-sm btn-danger" onclick="deleteUser('${u.username}')">Hapus</button>` : '<span style="color:#9ca3af;font-size:12px;">Utama</span>'}</td>
      `;
      tbody.appendChild(tr);
    });
  }

  function renderTechCheckboxes(selectedList = []) {
    const container = document.getElementById('assignedTechCheckboxes');
    container.innerHTML = '';
    users.filter(u => u.role === 'teknisi').forEach(u => {
      const isChecked = selectedList.includes(u.username);
      const label = document.createElement('label');
      label.className = 'tech-check-chip' + (isChecked ? ' checked' : '');
      label.innerHTML = `<input type="checkbox" value="${u.username}" ${isChecked ? 'checked' : ''}><span>@${u.username} (${u.nama})</span>`;
      const cb = label.querySelector('input');
      cb.addEventListener('change', () => {
        label.classList.toggle('checked', cb.checked);
        renderReadonlyTechPills(getSelectedTechUsernames());
      });
      container.appendChild(label);
    });
    renderReadonlyTechPills(selectedList);
  }

  function getSelectedTechUsernames() {
    return Array.from(document.querySelectorAll('#assignedTechCheckboxes input[type="checkbox"]:checked')).map(cb => cb.value);
  }

  function renderReadonlyTechPills(assignedList = []) {
    const wrap = document.getElementById('assignedTechReadonlyWrap');
    wrap.innerHTML = '';
    if (!assignedList || assignedList.length === 0) {
      wrap.innerHTML = '<span style="font-size:12.5px;color:#6b7280;">Belum ada petugas di-tag</span>';
      return;
    }
    assignedList.forEach(uname => {
      const techObj = users.find(u => u.username === uname);
      const span = document.createElement('span');
      span.className = 'tag-pill';
      span.textContent = techObj ? `@${techObj.username} (${techObj.nama})` : `@${uname}`;
      wrap.appendChild(span);
    });
  }

  function formatTanggalIndo(date, includeTime = false) {
    const hari = ['Minggu', 'Senin', 'Selasa', 'Rabu', 'Kamis', 'Jumat', 'Sabtu'];
    const bulan = ['Januari', 'Februari', 'Maret', 'April', 'Mei', 'Juni', 'Juli', 'Agustus', 'September', 'Oktober', 'November', 'Desember'];
    const base = `${hari[date.getDay()]}, ${date.getDate()} ${bulan[date.getMonth()]} ${date.getFullYear()}`;
    if (!includeTime) return base;
    return `${base} ${String(date.getHours()).padStart(2, '0')}:${String(date.getMinutes()).padStart(2, '0')} WIB`;
  }

  function generateNewWO(jenis = 'MAINTENANCE') {
    if (!isAdmin()) return;
    const now = new Date();
    const dd = String(now.getDate()).padStart(2, '0');
    const mm = String(now.getMonth() + 1).padStart(2, '0');
    const yy = String(now.getFullYear()).slice(-2);
    const rand = Math.floor(1000 + Math.random() * 9000);

    ['idPelanggan', 'namaPelanggan', 'noInternet', 'alamat', 'koordinat', 'keterangan', 'noHp', 'odp', 'paket', 'hasilRedaman', 'catatanTeknisi']
      .forEach(id => document.getElementById(id).value = '');

    currentKtpBase64 = '';
    renderKtpPreview('');
    document.getElementById('ktpFileInput').value = '';
    document.getElementById('woNumber').value = `#WO${dd}${mm}${yy}${rand}`;
    document.getElementById('jenisWo').value = jenis;
    document.getElementById('pembuatanWo').value = formatTanggalIndo(now);
    document.getElementById('selesaiWo').value = '-';
    document.getElementById('woStatusIndicator').innerHTML = '<span class="status-badge st-open">Draft / Proses</span>';
    toggleWoMode();
    showToast(`Form WO ${jenis} baru siap diisi!`);
  }

  async function saveTicket() {
    if (!isAdmin()) return;
    const assignedList = getSelectedTechUsernames();
    if (assignedList.length === 0) {
      showToast('Pilih minimal 1 petugas untuk di-tag!');
      return;
    }
    const woNum = document.getElementById('woNumber').value.trim();
    if (!woNum) return;

    const isDone = document.getElementById('selesaiWo').value.trim() && document.getElementById('selesaiWo').value.trim() !== '-';
    const existing = tickets.find(t => t.woNumber === woNum);

    const data = {
      woNumber: woNum,
      jenisWo: document.getElementById('jenisWo').value,
      idPelanggan: document.getElementById('idPelanggan').value.trim(),
      noInternet: document.getElementById('noInternet').value.trim(),
      namaPelanggan: document.getElementById('namaPelanggan').value.trim(),
      alamat: document.getElementById('alamat').value.trim(),
      koordinat: document.getElementById('koordinat').value.trim(),
      keterangan: document.getElementById('keterangan').value.trim(),
      noHp: document.getElementById('noHp').value.trim(),
      odp: document.getElementById('odp').value.trim(),
      paket: document.getElementById('paket').value.trim(),
      pembuatanWo: document.getElementById('pembuatanWo').value.trim(),
      selesaiWo: document.getElementById('selesaiWo').value.trim(),
      fotoKtp: currentKtpBase64,
      hasilRedaman: document.getElementById('hasilRedaman').value.trim(),
      catatanTeknisi: document.getElementById('catatanTeknisi').value.trim(),
      assignedTo: assignedList,
      completedBy: isDone ? (existing?.completedBy || `${currentUser.nama}`) : '',
      completedAt: isDone ? (existing?.completedAt || formatTanggalIndo(new Date(), true)) : '',
      status: isDone ? 'Selesai' : 'Proses'
    };

    const idx = tickets.findIndex(t => t.woNumber === data.woNumber);
    if (idx >= 0) tickets[idx] = data;
    else tickets.unshift(data);

    await pushToFirebase();
    renderTicketTable();
    renderHistoryTable();
    renderReadonlyTechPills(assignedList);
    document.getElementById('woStatusIndicator').innerHTML = `<span class="status-badge ${data.status === 'Selesai' ? 'st-done' : 'st-open'}">${data.status}</span>`;
    showToast(`WO ${data.woNumber} (${data.jenisWo}) tersimpan ke Cloud!`);
  }

  async function deleteTicketByNumber(woNum) {
    if (!isAdmin()) return;
    if (!confirm(`Hapus Working Order ${woNum}?`)) return;
    tickets = tickets.filter(t => t.woNumber !== woNum);
    await pushToFirebase();
    renderTicketTable();
    renderHistoryTable();
    if (document.getElementById('woNumber').value.trim() === woNum) {
      if (tickets.length > 0) loadTicket(tickets[0].woNumber);
      else generateNewWO('MAINTENANCE');
    }
    showToast(`WO ${woNum} dihapus.`);
  }

  function deleteCurrentTicket() {
    const woNum = document.getElementById('woNumber').value.trim();
    if (!woNum) return;
    if (!tickets.some(t => t.woNumber === woNum)) { generateNewWO('MAINTENANCE'); return; }
    deleteTicketByNumber(woNum);
  }

  function renderTicketTable() {
    const tbody = document.getElementById('ticketTableBody');
    tbody.innerHTML = '';
    const visibleTickets = isAdmin() ? tickets : tickets.filter(t => Array.isArray(t.assignedTo) && t.assignedTo.includes(currentUser.username));
    document.getElementById('ticketCount').textContent = visibleTickets.length;

    if (visibleTickets.length === 0) {
      tbody.innerHTML = `<tr><td colspan="6" style="text-align:center;color:#6b7280;padding:20px;">Belum ada tugas Working Order.</td></tr>`;
      return;
    }

    visibleTickets.forEach(t => {
      const assignedArr = Array.isArray(t.assignedTo) ? t.assignedTo : [];
      const pillsHtml = assignedArr.map(uname => `<span class="tag-pill" style="margin:2px;">@${uname}</span>`).join(' ');
      const jenisBadge = t.jenisWo === 'PSB'
        ? `<span class="status-badge type-psb">PSB</span>`
        : `<span class="status-badge type-mnt">MAINTENANCE</span>`;

      const tr = document.createElement('tr');
      tr.innerHTML = `
        <td><strong>${t.woNumber}</strong> ${jenisBadge}<br><span style="font-size:11px;color:#6b7280;">${t.pembuatanWo}</span></td>
        <td><strong>${t.namaPelanggan}</strong><br><span style="font-size:11.5px;color:#4b5563;">${t.paket || ''}</span></td>
        <td>${t.alamat}<br><span style="font-size:11px;color:#6b7280;">${t.odp ? 'ODP: ' + t.odp : ''}</span></td>
        <td>${pillsHtml}</td>
        <td><span class="status-badge ${t.status === 'Selesai' ? 'st-done' : 'st-open'}">${t.status}</span></td>
        <td>
          <div style="display:flex;gap:6px;flex-wrap:wrap;">
            <button class="btn-sm" onclick="loadTicket('${t.woNumber}')">${isAdmin() ? 'Edit' : 'Buka'}</button>
            ${isAdmin() ? `<button class="btn-sm btn-danger" onclick="deleteTicketByNumber('${t.woNumber}')">Hapus</button>` : ''}
          </div>
        </td>
      `;
      tbody.appendChild(tr);
    });
  }

  function renderHistoryTable() {
    const tbody = document.getElementById('historyTableBody');
    tbody.innerHTML = '';
    const completedTickets = tickets.filter(t => t.status === 'Selesai');
    document.getElementById('historyCount').textContent = completedTickets.length;

    if (completedTickets.length === 0) {
      tbody.innerHTML = `<tr><td colspan="6" style="text-align:center;color:#6b7280;padding:20px;">Belum ada histori Working Order yang selesai.</td></tr>`;
      return;
    }

    completedTickets.forEach(t => {
      const assignedArr = Array.isArray(t.assignedTo) ? t.assignedTo : [];
      const pillsHtml = assignedArr.map(uname => `<span class="tag-pill" style="margin:2px;">@${uname}</span>`).join(' ');
      const redamanText = t.hasilRedaman ? `<strong>Redaman: ${t.hasilRedaman}</strong><br>` : '';
      const catatanText = t.catatanTeknisi || t.keterangan || '-';
      const jenisBadge = t.jenisWo === 'PSB'
        ? `<span class="status-badge type-psb">PSB</span>`
        : `<span class="status-badge type-mnt">MAINTENANCE</span>`;

      const tr = document.createElement('tr');
      tr.innerHTML = `
        <td><strong>${t.woNumber}</strong> ${jenisBadge}</td>
        <td><strong>${t.namaPelanggan}</strong><br><span style="font-size:11.5px;color:#6b7280;">${t.alamat}</span></td>
        <td>${redamanText}<span style="font-size:12px;color:#374151;">${catatanText}</span></td>
        <td>${pillsHtml}</td>
        <td><strong>${t.completedBy || 'Teknisi'}</strong><br><span style="font-size:11.5px;color:#15803d;">${t.completedAt || t.selesaiWo}</span></td>
        <td><button class="btn-sm" onclick="loadTicket('${t.woNumber}')">Detail</button></td>
      `;
      tbody.appendChild(tr);
    });
  }

  function loadTicket(woNum) {
    const t = tickets.find(item => item.woNumber === woNum);
    if (!t) return;
    const assignedArr = Array.isArray(t.assignedTo) ? t.assignedTo : [];
    if (!isAdmin() && !assignedArr.includes(currentUser.username)) return;

    document.getElementById('woNumber').value = t.woNumber;
    document.getElementById('jenisWo').value = t.jenisWo || 'MAINTENANCE';
    document.getElementById('idPelanggan').value = t.idPelanggan || '';
    document.getElementById('noInternet').value = t.noInternet || '';
    document.getElementById('namaPelanggan').value = t.namaPelanggan || '';
    document.getElementById('alamat').value = t.alamat || '';
    document.getElementById('koordinat').value = t.koordinat || '';
    document.getElementById('keterangan').value = t.keterangan || '';
    document.getElementById('noHp').value = t.noHp || '';
    document.getElementById('odp').value = t.odp || '';
    document.getElementById('paket').value = t.paket || '';
    document.getElementById('pembuatanWo').value = t.pembuatanWo || '';
    document.getElementById('selesaiWo').value = t.selesaiWo || '-';
    document.getElementById('hasilRedaman').value = t.hasilRedaman || '';
    document.getElementById('catatanTeknisi').value = t.catatanTeknisi || '';

    currentKtpBase64 = t.fotoKtp || '';
    renderKtpPreview(currentKtpBase64);
    toggleWoMode();

    document.getElementById('woStatusIndicator').innerHTML =
      `<span class="status-badge ${t.status === 'Selesai' ? 'st-done' : 'st-open'}">${t.status}</span>`;

    if (isAdmin()) renderTechCheckboxes(assignedArr);
    else {
      renderReadonlyTechPills(assignedArr);
      document.getElementById('btnCompleteCurrentWO').style.display = t.status !== 'Selesai' ? 'inline-block' : 'none';
    }
    switchTab('wo');
  }

  async function completeCurrentTicket() {
    const woNum = document.getElementById('woNumber').value.trim();
    const idx = tickets.findIndex(item => item.woNumber === woNum);
    if (idx < 0) return;

    const now = new Date();
    tickets[idx].status = 'Selesai';
    tickets[idx].selesaiWo = formatTanggalIndo(now);
    tickets[idx].hasilRedaman = document.getElementById('hasilRedaman').value.trim();
    tickets[idx].catatanTeknisi = document.getElementById('catatanTeknisi').value.trim();
    tickets[idx].completedBy = `${currentUser.nama} (@${currentUser.username})`;
    tickets[idx].completedAt = formatTanggalIndo(now, true);

    await pushToFirebase();
    renderTicketTable();
    renderHistoryTable();
    loadTicket(woNum);
    showToast(`WO ${woNum} selesai & tersimpan ke Histori!`);
  }

  function copyWhatsApp() {
    const jenis = document.getElementById('jenisWo').value;
    const redaman = document.getElementById('hasilRedaman').value.trim();
    const catatan = document.getElementById('catatanTeknisi').value.trim();

    let text = `*WORKING ORDER — TENJO.LINK*\n*${document.getElementById('woNumber').value}*\n\n`;
    if (jenis === 'PSB') {
      text += `• *JENIS WO :* PSB\n• *NAMA PELANGGAN :* ${document.getElementById('namaPelanggan').value}\n• *ALAMAT :* ${document.getElementById('alamat').value}\n• *KOORDINAT :* ${document.getElementById('koordinat').value}\n• *NO. HANDPHONE :* ${document.getElementById('noHp').value}\n• *PAKET :* ${document.getElementById('paket').value}\n• *PEMBUATAN WO :* ${document.getElementById('pembuatanWo').value}\n• *SELESAI WO :* ${document.getElementById('selesaiWo').value}`;
    } else {
      text += `• *ID PELANGGAN :* ${document.getElementById('idPelanggan').value}\n• *NAMA PELANGGAN :* ${document.getElementById('namaPelanggan').value}\n• *NO. INTERNET :* ${document.getElementById('noInternet').value}\n• *ALAMAT :* ${document.getElementById('alamat').value}\n• *JENIS WO :* MAINTENANCE\n• *KOORDINAT :* ${document.getElementById('koordinat').value}\n• *KETERANGAN :* ${document.getElementById('keterangan').value}\n• *NO. HANDPHONE :* ${document.getElementById('noHp').value}\n• *ODP :* ${document.getElementById('odp').value}\n• *PAKET :* ${document.getElementById('paket').value}\n• *PEMBUATAN WO :* ${document.getElementById('pembuatanWo').value}\n• *SELESAI WO :* ${document.getElementById('selesaiWo').value}`;
    }
    if (redaman) text += `\n• *HASIL REDAMAN :* ${redaman}`;
    if (catatan) text += `\n• *CATATAN TEKNISI :* ${catatan}`;

    navigator.clipboard.writeText(text).then(() => showToast('Teks WO disalin ke clipboard!'));
  }

  function showToast(msg) {
    const t = document.getElementById('toast');
    t.textContent = msg;
    t.classList.add('show');
    setTimeout(() => t.classList.remove('show'), 2800);
  }

  (async function init() {
    await syncFromFirebase(false);
    const savedSession = localStorage.getItem(STORAGE_SESSION);
    if (savedSession) {
      try {
        currentUser = JSON.parse(savedSession);
        const latestUser = users.find(u => u.username === currentUser.username);
        if (latestUser) { currentUser = latestUser; enterApp(); }
      } catch (e) {}
    }
  })();
</script>
</body>
</html>
