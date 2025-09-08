# tugas-kka-choirul-rafi-x9
<!DOCTYPE html>
<html>
<head>
    <title>Luas Segitiga</title>
</head>
<body>
    <h2>Hitung Luas Segitiga</h2>
    <label>Alas: <input type="number" id="alas"></label><br>
    <label>Tinggi: <input type="number" id="tinggi"></label><br><br>
    <button onclick="hitungLuas()">Hitung</button>
    <p id="hasil"></p>

    <script>
        function hitungLuas() {
            let alas = parseFloat(document.getElementById('alas').value);
            let tinggi = parseFloat(document.getElementById('tinggi').value);
            let luas = 0.5 * alas * tinggi;
            document.getElementById('hasil').innerText = "Luas segitiga adalah: " + luas;
        }
    </script>
</body>
</html>
