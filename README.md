<!DOCTYPE html>
<html>

    <head>
        <meta charset="utf-8">
        <meta name="description" content="Coca Cola es una bebida hidratante">
        <meta name="keywords" content="coca, cola, refresco, gaseosa">
        <title>Inicio - Coca Cola </title>
        <link rel="shortcut icon" href="img/favicon.png">
        <link rel="preconnect" href="https://fonts.googleapis.com">
        <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
        <link href="https://fonts.googleapis.com/css2?family=Roboto:wght@100;300;400;500;700;900&display=swap" rel="stylesheet">
        <link rel="stylesheet" href="css/normalize.css">
        <link rel="stylesheet" href="style.css">
        <script src="https://kit.fontawesome.com/ff81df8fa9.js" crossorigin="anonymous"></script>
    </head>
 
    <body>  
       <header class="header">
  <div class="logo-container">
    <img src="Img/COCA COLA LOGO.png" alt="Logo Coca-Cola" class="logo" height="50px">
  </div>

  <nav class="nav">
    <ul> 
      <li><a href="#">Inicio</a></li>
      <li><a href="#">Productos</a></li>
      <li><a href="#">Servicios</a></li>
      <li><a href="#">Contacto</a></li>
    </ul>
  </nav>
</header>

        <main>
           <section id="inicio">
                <img src="Img/COCA COLA.jpeg" alt="Banner principal Coca-Cola">
                <div class="bloque-inicio">
                <h1>Bienvenidos a Coca-Cola</h1>
    <p>
      Coca-Cola es una bebida gaseosa reconocida mundialmente, vendida en tiendas, restaurantes y máquinas expendedoras.
    </p>
    <a href="#nosotros" class="boton boton-rojo">Ver más</a>
  </div>
</section> 

            <section id="nosotros" class="seccion">     
                <div class="container">
                    <p><b>El 8 de mayo de 1886, en la farmacia Jacobs, en Atlanta, el farmacéutico 
                    John Stith Pemberton comenzó la comercialización de un jarabe ideado para 
                    combatir los problemas de digestión que además aportase energía. Durante los 
                    primeros tiempos, vendía cada día alrededor de nueve vasos, a un precio de 5 
                    centavos por vaso.</b></p>
                </div>
            </section> 
            <section id="servicios" class="seccion">
    <div class="container">
        <div class="row">
            <!-- SERVICIO 1 -->
            <div class="columna columna-33">
                <div class="bloque-servicio">
                    <div class="bloque-img-servicio">
                        <img src="img/COCA COLA.jpeg" alt="Coca-Cola clásica">
                    </div>
                    <div class="bloque-contenido-servicio">
                        <h3>Servicio 1</h3>
                        <p>Desde finales del siglo XIX hasta mediados del siglo XX, la multinacional ha logrado distribuirse por todos los países, exceptuando Corea del Norte y Cuba. En la siguiente tabla se mencionan los países por fecha de inicio de producción nacional.</p>
                        <a href="#" class="boton boton-blanco">Ver más</a>
                    </div>
                </div>
            </div>

            <!-- SERVICIO 2 -->
            <div class="columna columna-33">
                <div class="bloque-servicio">
                    <div class="bloque-img-servicio">
                        <img src="img/Coca Cola Zero with one light set up.jpeg" alt="Coca-Cola Zero">
                    </div>
                    <div class="bloque-contenido-servicio">
                        <h3>Servicio 2</h3>
                        <p>Desde finales del siglo XIX hasta mediados del siglo XX, la multinacional ha logrado distribuirse por todos los países, exceptuando Corea del Norte y Cuba. En la siguiente tabla se mencionan los países por fecha de inicio de producción nacional.</p>
                        <a href="#" class="boton boton-blanco">Ver más</a>
                    </div>
                </div>
            </div>

            <!-- SERVICIO 3 -->
            <div class="columna columna-33">
                <div class="bloque-servicio">
                    <div class="bloque-img-servicio cuadrado-perfecto">
                        <img src="img/Coca COLA 2.jpg" alt="Coca-Cola en grupo de latas">
                    </div>
                    <div class="bloque-contenido-servicio">
                        <h3>Servicio 3</h3>
                        <p>Desde finales del siglo XIX hasta mediados del siglo XX, la multinacional ha logrado distribuirse por todos los países, exceptuando Corea del Norte y Cuba. En la siguiente tabla se mencionan los países por fecha de inicio de producción nacional.</p>
                        <a href="#" class="boton boton-blanco">Ver más</a>
                    </div>
                </div>
            </div>
        </div>
    </div>
</section>

            <section class="galeria">
  <h2>Nuestros Momentos con Coca-Cola</h2>
  <div class="galeria-container">
    <img src="img/Coca Cola 1.webp" alt="Coca-Cola imagen 1">
    <img src="img/Coca Cola 2.webp" alt="Coca-Cola imagen 2">
    <img src="img/Coca Cola 3.webp" alt="Coca-Cola imagen 3">
    <img src="img/Coca Cola 4.webp" alt="Coca-Cola imagen 4">
    <img src="img/Coca Cola 5.webp" alt="Coca-Cola imagen 5">
    <img src="img/Coca Cola 6.webp" alt="Coca-Cola imagen 6">
    <img src="Img/Coca Cola 7.webp" alt="Coca-Cola imagen 7">
    <img src="Img/Coca Cola 9.webp" alt="Coca Cola imagen 8">
  </div>
</section>

            <section id="contactenos" class="contacto-seccion">
  <div class="container">
    <h2 class="titulo-formulario">Contáctanos y vive la experiencia Coca-Cola</h2>
    <p class="descripcion-formulario">
      Cuéntanos sobre ti y recibe información exclusiva sobre nuestros productos, promociones y experiencias únicas.
    </p>

    <form action="#" method="post" class="formulario-contacto">
      <div class="form-grupo">
        <label for="nombre">Nombre completo</label>
        <input type="text" id="nombre" name="nombre" placeholder="Ingresa tu nombre completo" required>
      </div>

      <div class="form-grupo">
        <label for="edad">Edad</label>
        <input type="number" id="edad" name="edad" placeholder="Tu edad" min="10" max="100" required>
      </div>

      <div class="form-grupo">
        <label for="email">Correo electrónico</label>
        <input type="email" id="email" name="email" placeholder="ejemplo@correo.com" required>
      </div>

      <div class="form-grupo">
        <label for="genero">Género</label>
        <select id="genero" name="genero">
          <option value="">Selecciona</option>
          <option value="femenino">Femenino</option>
          <option value="masculino">Masculino</option>
          <option value="otro">Otro</option>
        </select>
      </div>

      <div class="form-grupo">
        <label>Intereses</label>
        <div class="checkbox-grupo">
          <label><input type="checkbox" name="intereses" value="nuevos-productos"> Nuevos productos</label>
          <label><input type="checkbox" name="intereses" value="promociones"> Promociones</label>
          <label><input type="checkbox" name="intereses" value="eventos"> Eventos</label>
        </div>
      </div>

      <div class="form-grupo">
  <label for="direccion">Dirección de envío</label>
  <input type="text" id="direccion" name="direccion" placeholder="Ingresa la dirección donde deseas recibir tu producto" required>
    </div>

      <div class="form-grupo">
        <label for="mensaje">Mensaje o comentario</label>
        <textarea id="mensaje" name="mensaje" rows="4" placeholder="Escríbenos tus comentarios..."></textarea>
      </div>

      <div class="form-grupo boton-centro">
        <button type="submit" class="boton-enviar">Enviar mensaje</button>
      </div>
    </form>

   <div class="mapa-container">
  <div id="map" style="width: 100%; height: 400px; border-radius: 20px;"></div>
</div>

  </div>
</section>

        
        </main>
        <footer class="footer">
  <div class="container-footer">
    <div class="footer-row">
      
      <!-- COLUMNA 1 --> 
      <div class="footer-logo-container">
  <img src="Img/LOGO 2.png" alt="Logo Coca-Cola" class="footer-logo-bg">
  <p class="footer-overlay-text">
    Coca-Cola es una bebida carbonatada de tipo refresco que se ha convertido en una de las más reconocidas y consumidas a nivel mundial. 
    Fue creada en 1886 por el farmacéutico John S. Pemberton en Atlanta, Georgia, y ha evolucionado hasta convertirse en un ícono de la cultura popular.
  </p>
</div>
  

      <!-- COLUMNA 2 -->
      <div class="footer-col">
        <h3>Temas Relacionados</h3>
        <ul>
          <li><a href="#">Historia de Coca-Cola</a></li>
          <li><a href="#">Sostenibilidad</a></li>
          <li><a href="#">Innovación</a></li>
        </ul>
      </div>

      <!-- COLUMNA 3 -->
      <div class="footer-col">
        <h3>Datos de Contacto</h3>
        <ul>
          <li><i class="fa-solid fa-envelope"></i> diazcristiancamilo6@gmail.com</li>
          <li><i class="fa-solid fa-phone"></i> +57 3126689679</li>
          <li><i class="fa-solid fa-location-dot"></i> Calle 4aw #29-67 <br>Neiva, Huila - Colombia</li>
        </ul>
      </div>

      <!-- COLUMNA 4 -->
      <div class="footer-col">
        <h3>Síguenos</h3>
        <div class="redes">
          <a href="#"><i class="fa-brands fa-facebook-f"></i></a>
          <a href="#"><i class="fa-brands fa-instagram"></i></a>
          <a href="#"><i class="fa-brands fa-twitter"></i></a>
          <a href="#"><i class="fa-brands fa-youtube"></i></a>
        </div>
      </div>
    </div>
  </div>

  <div class="barra-footer">
    &copy; 2025 Coca-Cola Company — Todos los derechos reservados.
  </div>
</footer>
 
       <script
  src="https://maps.googleapis.com/maps/api/js?key=AIzaSyAMBSsrt19IVB0jYIQARatAJGtVc2v_b0k&libraries=places&callback=initMap"
  async
  defer
></script>


<script>
  function initMap() {
    const defaultLocation = { lat: 4.5709, lng: -74.2973 }; // Centro de Colombia
    const map = new google.maps.Map(document.getElementById("map"), {
      center: defaultLocation,
      zoom: 6,
    });

    const marker = new google.maps.Marker({
      map: map,
      position: defaultLocation,
    });

    const input = document.getElementById("direccion");
    const autocomplete = new google.maps.places.Autocomplete(input, {
      componentRestrictions: { country: "co" },
      fields: ["geometry", "name"],
    });

    autocomplete.addListener("place_changed", function () {
      const place = autocomplete.getPlace();
      if (!place.geometry || !place.geometry.location) return;

      // Mueve el mapa al nuevo lugar
      map.setCenter(place.geometry.location);
      map.setZoom(15);

      // Mueve el marcador a la nueva ubicación
      marker.setPosition(place.geometry.location);
    });
  }

  window.initMap = initMap;
</script>


    </body>
</html>
