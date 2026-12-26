<!DOCTYPE html>
<html lang="id">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>Dashboard Pendaftaran Pasien Rawat Jalan</title>
  <link rel="stylesheet" href="style.css">
  <script src="script.js" defer></script>
</head>
<body>
  <header class="topbar">
    <a class="brand" href="#dashboard" aria-label="Dashboard pendaftaran rawat jalan">
      <span class="brand-icon" aria-hidden="true">+</span>
      <span><strong>Rawat Jalan</strong><small>Pendaftaran &amp; Antrean Poli</small></span>
    </a>
    <p class="today-label" id="todayLabel"></p>
  </header>

  <main class="main-content" id="dashboard">
    <section class="page-heading">
      <p class="eyebrow">Dashboard Rumah Sakit</p>
      <h1>Pendaftaran Pasien Rawat Jalan</h1>
      <p class="muted">Daftarkan pasien dan pantau antrean poli hari ini.</p>
    </section>

    <section class="stats-grid" aria-label="Ringkasan statistik">
      <article class="stat-card">
        <span class="stat-icon stat-icon-blue" aria-hidden="true">&#9638;</span>
        <div><p>Total Pasien Hari Ini</p><strong id="totalPatients">0</strong></div>
      </article>
      <article class="stat-card">
        <span class="stat-icon stat-icon-orange" aria-hidden="true">&#9716;</span>
        <div><p>Sisa Antrean</p><strong id="remainingQueue">0</strong></div>
      </article>
      <article class="stat-card">
        <span class="stat-icon stat-icon-green" aria-hidden="true">&#9638;</span>
        <div>
          <p>BPJS vs Umum</p>
          <strong class="payment-stats"><span>BPJS <b id="bpjsCount">0</b></span><span>Umum <b id="generalCount">0</b></span></strong>
        </div>
      </article>
      <article class="stat-card">
        <span class="stat-icon stat-icon-purple" aria-hidden="true">+</span>
        <div><p>Sisa Kuota Poli</p><strong id="remainingQuota">300</strong><small>20 per poli</small></div>
      </article>
    </section>

    <section class="panel" aria-labelledby="formTitle">
      <div class="section-heading">
        <div><p class="eyebrow">Pendaftaran</p><h2 id="formTitle">Input Data Pasien</h2></div>
        <span class="section-note">Masukkan No. RM untuk mencari data pasien</span>
      </div>

      <form id="patientForm">
        <div class="form-grid">
          <div class="field">
            <label for="medicalRecord">No. Rekam Medis (6 digit) <span class="required">*</span></label>
            <input id="medicalRecord" name="medicalRecord" type="text" inputmode="numeric"
                   autocomplete="off" maxlength="6" pattern="[0-9]{6}"
                   placeholder="Contoh: 100001" required>
            <small class="field-help">Data pasien dicari setelah 6 digit dimasukkan.</small>
          </div>
          <div class="field">
            <label for="nik">NIK</label>
            <input id="nik" name="nik" type="text" readonly placeholder="Terisi otomatis">
          </div>
          <div class="field">
            <label for="fullName">Nama Lengkap</label>
            <input id="fullName" name="fullName" type="text" readonly placeholder="Terisi otomatis">
          </div>
          <div class="field">
            <label for="gender">Jenis Kelamin</label>
            <input id="gender" name="gender" type="text" readonly placeholder="Terisi otomatis">
          </div>
          <div class="field">
            <label for="birthDate">Tanggal Lahir</label>
            <input id="birthDate" name="birthDate" type="date" readonly>
          </div>
          <div class="field">
            <label for="ageDisplay">Umur</label>
            <input id="ageDisplay" name="ageDisplay" type="text" readonly placeholder="Terisi otomatis">
          </div>
          <div class="field field-full">
            <label for="address">Alamat</label>
            <textarea id="address" name="address" rows="2" readonly placeholder="Terisi otomatis"></textarea>
          </div>
          <div class="field">
            <label for="clinic">Poli Tujuan <span class="required">*</span></label>
            <select id="clinic" name="clinic" required>
              <option value="">Pilih poli</option>
            </select>
          </div>
          <div class="field">
            <label for="payment">Jenis Pembayaran <span class="required">*</span></label>
            <select id="payment" name="payment" required>
              <option value="">Pilih pembayaran</option>
              <option value="Umum">Umum</option>
              <option value="BPJS">BPJS</option>
            </select>
          </div>
          <div class="field field-full">
            <label for="complaint">Keluhan Singkat <span class="required">*</span></label>
            <textarea id="complaint" name="complaint" rows="3" maxlength="300"
                      required placeholder="Tuliskan keluhan utama pasien"></textarea>
          </div>
        </div>
        <p id="lookupMessage" class="lookup-message" role="status" aria-live="polite"></p>
        <div class="form-footer">
          <p id="formMessage" class="form-message" role="status" aria-live="polite"></p>
          <button class="button" type="submit">Daftarkan Pasien</button>
        </div>
      </form>
    </section>

    <section class="panel" aria-labelledby="queueTitle">
      <div class="section-heading section-heading-responsive">
        <div><p class="eyebrow">Pemantauan</p><h2 id="queueTitle">Antrean Pasien Hari Ini</h2></div>
        <div class="search-box">
          <label class="sr-only" for="searchInput">Cari nama atau poli</label>
          <input id="searchInput" type="search" placeholder="Cari nama pasien atau poli...">
        </div>
      </div>
      <div class="table-wrap">
        <table>
          <thead>
            <tr>
              <th>Antrean</th><th>No. RM</th><th>Nama Pasien</th><th>Poli</th>
              <th>Pembayaran</th><th>Keluhan</th><th>Status</th><th>Aksi</th>
            </tr>
          </thead>
          <tbody id="queueTableBody"></tbody>
        </table>
      </div>
      <p id="emptyState" class="empty-state">Belum ada pasien yang didaftarkan.</p>
    </section>
  </main>
</body>
</html>
