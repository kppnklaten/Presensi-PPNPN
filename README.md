# Presensi-PPNPN
<!DOCTYPE html>
<html>
<head>
  <base target="_top">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>Presensi PPNPN - KPPN Klaten</title>
  <style>
    body { font-family: sans-serif; text-align: center; padding: 20px; background-color: #f0f2f5; }
    .card { background: white; padding: 20px; border-radius: 12px; box-shadow: 0 2px 10px rgba(0,0,0,0.1); max-width: 400px; margin: auto; }
    select, button { width: 100%; padding: 12px; margin: 8px 0; border-radius: 6px; box-sizing: border-box; font-size: 16px; border: 1px solid #ccc; }
    button { background-color: #1a73e8; color: white; border: none; font-weight: bold; cursor: pointer; margin-top: 15px; }
    button:disabled { background-color: #ccc; }
    #video { width: 100%; border-radius: 8px; display: none; transform: scaleX(-1); margin-top: 10px; }
    #status { margin-top: 10px; font-weight: bold; color: #1a73e8; }
    label { display: block; text-align: left; font-size: 14px; font-weight: bold; margin-top: 10px; color: #555; }
    .hidden { display: none; }
  </style>
</head>
<body>

<div class="card">
  <h2>Presensi PPNPN</h2>
  <p>KPPN Klaten</p>

  <label>Nama Satpam:</label>
  <select id="nama">
    <option value="">-- Pilih Nama --</option>
    <option value="Anita Yulianti">Anita Yulianti</option>
    <option value="Apriyanto Budi Utomo">Apriyanto Budi Utomo</option>
    <option value="Daru Cahyana">Daru Cahyana</option>
    <option value="Muhammad Hidayat">Muhammad Hidayat</option>
    <option value="Widoyo">Widoyo</option>
  </select>

  <label>Keterangan:</label>
  <select id="status_absen">
    <option value="">-- Pilih Keterangan --</option>
    <option value="Clock In">Clock In (Masuk)</option>
    <option value="Clock Out">Clock Out (Pulang)</option>
  </select>

  <label>Status Presensi:</label>
  <select id="status_presensi">
    <option value="">-- Pilih Status Presensi --</option>
    <option value="Sesuai Jadwal">Sesuai Jadwal</option>
    <option value="Lembur">Lembur</option>
  </select>

  <button id="btnProses" onclick="mulai()">AMBIL FOTO & ABSEN</button>

  <video id="video" autoplay playsinline></video>
  <canvas id="canvas" style="display:none;"></canvas>
  <div id="status"></div>
</div>

<script>
  // URL backend Apps Script (doPost) - JANGAN diubah, biarkan tetap ke script.google.com
  const webAppUrl = "https://script.google.com/macros/s/AKfycbzWY9r3GBG_9ZOr7uwpHqzJGUYo1d6zviisS-c7CoZahdsO5JXdAtbZc2iHPUYcouOg/exec";

  async function mulai() {
    const nama = document.getElementById("nama").value;
    const ket = document.getElementById("status_absen").value;
    const statusPresensi = document.getElementById("status_presensi").value;

    if (!nama || !ket || !statusPresensi) return alert("Lengkapi semua pilihan dulu Wak!");

    const btn = document.getElementById("btnProses");
    const status = document.getElementById("status");
    btn.disabled = true;
    status.innerText = "📍 Mencari lokasi...";

    navigator.geolocation.getCurrentPosition(async (pos) => {
      const lat = pos.coords.latitude;
      const lng = pos.coords.longitude;
      status.innerText = "📸 Menyiapkan kamera...";

      try {
        const stream = await navigator.mediaDevices.getUserMedia({ video: { facingMode: "user" } });
        const video = document.getElementById('video');
        video.style.display = "block";
        video.srcObject = stream;

        setTimeout(() => {
          const canvas = document.getElementById('canvas');
          canvas.width = video.videoWidth;
          canvas.height = video.videoHeight;
          canvas.getContext('2d').drawImage(video, 0, 0);
          const foto = canvas.toDataURL('image/jpeg', 0.5);
          stream.getTracks().forEach(t => t.stop());
          video.style.display = "none";

          kirimData(nama, foto, lat, lng, ket, statusPresensi);
        }, 2000);
      } catch (e) {
        alert("Izin kamera ditolak! Detail: " + e.name + " - " + e.message);
        btn.disabled = false;
      }
    }, (e) => {
      alert("GPS tidak aktif!");
      btn.disabled = false;
    }, {enableHighAccuracy: true});
  }

  function kirimData(nama, foto, lat, lng, ket, statusPresensi) {
    document.getElementById("status").innerText = "⏳ Mengirim data...";
    fetch(webAppUrl, {
      method: "POST",
      body: JSON.stringify({
        nama: nama,
        foto: foto,
        lat: lat,
        lng: lng,
        status_absen: ket,
        status_presensi: statusPresensi,
        device: navigator.userAgent
      })
    })
    .then(r => r.text())
    .then(res => {
      if (res === "RADIUS TERLALU JAUH") {
        alert("🚨 GAGAL: ANDA DI LUAR RADIUS 50 METER!");
      } else {
        alert("✅ Absen Berhasil!");
      }
      location.reload();
    })
    .catch(e => {
      alert("Error koneksi!");
      location.reload();
    });
  }
</script>
</body>
</html>
