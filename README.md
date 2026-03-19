# c10175-medicalequipmenttransfer.github.io
c10 175 transfer medical equipment
<!DOCTYPE html>
<html>
<head>
  <title>Hospital Transfer</title>
</head>
<body>
  <h2>Transfer Update</h2>

  <div id="info"></div>

  <label>Status:</label>
  <select id="status">
    <option>Picked Up</option>
    <option>In Transit</option>
    <option>Delivered</option>
  </select>

  <br><br>
  <button onclick="update()">Update</button>

  <script>
    const urlParams = new URLSearchParams(window.location.search);
    const id = urlParams.get('id');

    document.getElementById("info").innerText = "Transfer ID: " + id;

    function update() {
      const status = document.getElementById("status").value;

      fetch("https://script.google.com/macros/s/YOUR_SCRIPT_ID/exec", {
        method: "POST",
        body: JSON.stringify({
          id: id,
          status: status
        })
      })
      .then(res => res.text())
      .then(data => alert("Updated!"));
    }
  </script>
</body>
</html>
