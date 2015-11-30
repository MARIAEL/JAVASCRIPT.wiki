```html
<!doctype html>
<html lang="en">
<head>
	<meta charset="UTF-8">
	<title>jquery</title>
	
	<!--Aquí empieza el codigo para usar jquery-->
	
	<script src="https://code.jquery.com/jquery-1.11.3.min.js"></script>
	<script>
	$(document).ready(function(){
		$("#parrafo").click(function(){
			$("#titulo").text("verde");
			$("p").hide();
		})
		
		$("#titulo").click(function(){
			$("p").show();
		})
		
	})
	</script>
	
	<!--Aquí termina el codigo para usar jquery-->
	
	
</head>
<body>
	<h1 id="titulo"></h1>
	<p onclick="envia('rojo')">haz click aqui</p>
	<p id="parrafo">esto funciona con jquery</p>
</body>
</html>

```

![](http://grabilla.com/05b1e-2840256a-3d70-4542-967e-23b03fb3587c.png)

De modo que cuando pulsemos sobre la id parrafo nos mostrará el texto indicado en la función definida en la script que contiene el jquery.  

De este código, hay que recoger el siguiente fragmento para utilizar la librería de **jquery**  

```html

<script src="https://code.jquery.com/jquery-1.11.3.min.js"></script>
	<script>
	$(document).ready(function(){
		$("#parrafo").click(function(){
			$("#titulo").text("verde");
			$("p").hide();
		})
		
		$("#titulo").click(function(){
			$("p").show();
		})
		
	})
	</script>
```  
