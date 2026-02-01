<!DOCTYPE html>
<html lang="id">
<head>
  <meta charset="UTF-8">
  <title>Dashboard Rekap Roleplay RO 11 Yogyakarta</title>
  <link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.2/dist/css/bootstrap.min.css">
  <link rel="stylesheet" href="https://cdn.datatables.net/1.13.6/css/jquery.dataTables.min.css">
</head>
<body class="bg-light">

<div class="container my-4">
  <h2 class="text-center mb-4">Dashboard Laporan MT</h2>

  <!-- Filter -->
  <div class="row mb-3">
    <div class="col-md-4">
      <label for="filterCabang" class="form-label">Cabang</label>
      <select id="filterCabang" class="form-select">
        <option value="">Semua</option>
      </select>
    </div>
    <div class="col-md-4">
      <label for="filterUnit" class="form-label">Unit</label>
      <select id="filterUnit" class="form-select">
        <option value="">Semua</option>
      </select>
    </div>
  </div>

  <!-- Grafik -->
  <div class="card mb-4">
    <div class="card-body">
      <canvas id="grafik"></canvas>
    </div>
  </div>

  <!-- Tabel -->
  <div class="card">
    <div class="card-body">
      <table id="tabelLaporan" class="display" style="width:100%">
        <thead>
          <tr>
            <th>Cabang</th>
            <th>Unit</th>
            <th>Bulan</th>
            <th>Nilai</th>
          </tr>
        </thead>
        <tbody></tbody>
      </table>
    </div>
  </div>
</div>

<script src="https://code.jquery.com/jquery-3.7.1.min.js"></script>
<script src="https://cdn.datatables.net/1.13.6/js/jquery.dataTables.min.js"></script>
<script src="https://cdn.jsdelivr.net/npm/chart.js"></script>

<script>
const SHEET_ID = "2PACX-1vRbokJSG-en1A6NVG3DQYp45c7tEkh9S6f3iiT6y5dibaFgv8T3trsQvvMrq4elAU0tntMvmYRk6JGQ/pubhtml"; 
const SHEET_NAME = "Sheet1"; // ganti sesuai nama sheet
const URL = `https://docs.google.com/spreadsheets/d/e/2PACX-1vRbokJSG-en1A6NVG3DQYp45c7tEkh9S6f3iiT6y5dibaFgv8T3trsQvvMrq4elAU0tntMvmYRk6JGQ/pubhtml`;

fetch(URL)
  .then(res => res.text())
  .then(data => {
    // Google Sheets JSON perlu dipotong
    const json = JSON.parse(data.substr(47).slice(0, -2));
    const rows = json.table.rows.map(r => r.c.map(c => c ? c.v : ""));
    
    // Masukkan data ke tabel
    const tbody = document.querySelector("#tabelLaporan tbody");
    rows.forEach(r => {
      const tr = document.createElement("tr");
      r.forEach(cell => {
        const td = document.createElement("td");
        td.textContent = cell;
        tr.appendChild(td);
      });
      tbody.appendChild(tr);
    });

    // Inisialisasi DataTable
    const table = $('#tabelLaporan').DataTable();

    // Isi dropdown filter
    const cabangSet = new Set(rows.map(r => r[0]));
    const unitSet = new Set(rows.map(r => r[1]));
    cabangSet.forEach(c => $("#filterCabang").append(`<option value="${c}">${c}</option>`));
    unitSet.forEach(u => $("#filterUnit").append(`<option value="${u}">${u}</option>`));

    // Filter event
    $('#filterCabang, #filterUnit').on('change', function() {
      table.column(0).search($('#filterCabang').val())
           .column(1).search($('#filterUnit').val())
           .draw();
    });

    // Grafik
    const bulan = rows.map(r => r[2]);
    const nilai = rows.map(r => parseFloat(r[3]));
    new Chart(document.getElementById('grafik'), {
      type: 'bar',
      data: {
        labels: bulan,
        datasets: [{
          label: 'Nilai',
          data: nilai,
          backgroundColor: '#007bff'
        }]
      }
    });
  });
</script>
</body>
</html>
