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