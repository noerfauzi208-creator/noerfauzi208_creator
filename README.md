<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <title>Ganti Warna</title>
    <style>
        body {
            font-family: Arial, sans-serif;
            text-align: center;
            padding-top: 50px;
            transition: background-color 0.5s;
        }
        button {
            padding: 10px 20px;
            font-size: 16px;
            cursor: pointer;
        }
    </style>
</head>
<body>

    <h2>Ganti Warna Background</h2>

    <button onclick="gantiWarna()">Klik Ganti Warna</button>
    <br><br>

    <label>Pilih warna sendiri:</label>
    <input type="color" onchange="pilihWarna(this.value)">

    <script>
        // daftar warna acak
        const warna = ["red", "blue", "green", "yellow", "purple", "orange"];

        function gantiWarna() {
            const randomIndex = Math.floor(Math.random() * warna.length);
            document.body.style.backgroundColor = warna[randomIndex];
        }

        function pilihWarna(warnaUser) {
            document.body.style.backgroundColor = warnaUser;
        }
    </script>

</body>
</html>
