# ROJANO_MONROY_JOSEROBERTO
TAREA
</body>
</html>
<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8">
  <title>Portal Web</title>
  <style>
    table {
      width: 100%;
      height: 100vh;
      border: 1px solid black;
    }
    td {
      text-align: center;
      vertical-align: middle;
    }
    button {
      padding: 20px 40px;
      font-size: 18px;
      font-weight: bold;
      background-color: lightblue;
      border: none;
      border-radius: 8px;
      cursor: pointer;
    }
    button:hover {
      background-color: deepskyblue;
      color: white;
    }
  </style>
</head>
<body>
  <h1>Portal Web</h1>
  <table>
    <tr>
      <td>
        <button onclick="abrirTabla()">Botón 1: Tabla</button>
      </td>
      <td>
        <button onclick="abrirImagenes()">Botón 2: Imagen HTML</button>
      </td>
    </tr>
    <tr>
      <td>
        <button onclick="abrirFuentes()">Botón 3: Fuente</button>
      </td>
      <td></td>
    </tr>
  </table>

  <script>
    function abrirTabla() {
      let nuevaVentana = window.open("", "_blank");
      nuevaVentana.document.write(`
        <!DOCTYPE html>
        <html lang="es">
        <head>
          <meta charset="UTF-8">
          <title>Página 1: Tabla</title>
          <style>
            table {width:100%;height:100vh;border-collapse:collapse;}
            td {border:1px solid black;text-align:center;vertical-align:middle;font-size:24px;}
          </style>
        </head>
        <body>
          <h1>Página 1: Tabla</h1>
          <table>
            <tr><td>Celda 1</td><td>Celda 2</td></tr>
          </table>
          <button onclick="window.close()">Cerrar ventana</button>
        </body>
        </html>
      `);
    }

        <!DOCTYPE html>
        <html lang="es">
        <head>
          <meta charset="UTF-8">
          <title>Fuente</title>
          <style>
            table {width:100%;height:100vh;border-collapse:collapse;}
            td {border:1px solid black;text-align:justify;vertical-align:middle;font-size:18px;font-family:Verdana;color:darkblue;padding:10px;}
            h1 {text-align:center;color:darkgreen;}
          </style>
        </head>
        <body>
          <h1>Fuente</h1>
          <table>
            <tr>
              <td><img src="img/p.png" alt="Etiqueta P" width="100"><br><b>&lt;p&gt;</b></td>
              <td>Etiqueta para párrafos de texto.</td>
            </tr>
            <tr>
              <td><img src="img/img.png" alt="Etiqueta IMG" width="100"><br><b>&lt;img&gt;</b></td>
              <td>Etiqueta para insertar imágenes.</td>
            </tr>
          </table>
          <button onclick="window.close()">Cerrar ventana</button>
        </body>
        </html>
      `);
    }
  </script>
</body>
</html>

<button onclick="abrirImagenes()">Botón 2: Imagen HTML</button>

<script>
  function abrirImagenes() {
    let nuevaVentana = window.open("", "_blank");
    nuevaVentana.document.write(`
      <!DOCTYPE html>
      <html lang="es">
      <head>
        <meta charset="UTF-8">
        <title>Imagen HTML</title>
        <style>
          table {
            width: 100%;
            height: 100vh;
            border-collapse: collapse;
          }
          td {
            border: 1px solid black;
            text-align: center;
            vertical-align: middle;
            font-size: 18px;
            padding: 10px;
          }
          h1 {
            text-align: center;
            color: darkred;
          }
        </style>
      </head>
      <body>
        <h1>Imagen HTML</h1>
        <table>
          <tr>
            <td>
              <img src="img/p.png" alt="Etiqueta P" width="100"><br>
              <b>&lt;p&gt;</b><br>
              Etiqueta para párrafos de texto.
            </td>
            <td>
              <img src="img/img.png" alt="Etiqueta IMG" width="100"><br>
              <b>&lt;img&gt;</b><br>
              Etiqueta para insertar imágenes.
            </td>
          </tr>
        </table>
        <button onclick="window.close()">Cerrar ventana</button>
      </body>
      </html>
    `);
  }
</script>
![como-insertar-imagenes-en-html](https://github.com/user-attachments/assets/66764a1d-2d98-48fc-ad78-18b90336f262)
