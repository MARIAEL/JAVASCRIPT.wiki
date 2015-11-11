```html  
<!doctype html>
<html lang="es">
<head>
	<meta charset="UTF-8">
	<title>Document</title>
	
	<script>
	var edad;
	edad = 32;
	
	</script>
</head>
<body>
	
</body>
</html>

```


**// declarar variable**

var color;

**// Asignación**

color = "blanco";

**// ambos a la vez**

var  precio = 3;

**// uso de variables**

Cuando hay varias variables es conveniente declarar primero las variables y luego definirlas.
```html 
<!doctype html>
<html lang="es">
<head>
	<meta charset="UTF-8">
	<title>Document</title>
	
	<script>
	
	//definir variables
	var edad;
	var doble;
	
	//realizar cálculos
	edad = 32;
	doble = edad * 2;
	
	
	
	alert(edad);

document.write("Tu edad es "+ edad + " <br>" + "El doble de tu edad es "+ doble);
	
	
	</script>
</head>
<body>
	
</body>
</html>
```
var nombre;

nombre = "Juan";

document.write("Hola");

document.write(nombre);

document.write("Hola" +  Juan);

**// cálculos con variables**

var precio = 50;

var impuesto = 50*10/100;

alert("El impuesto es " +  precio + " y el impuesto " + impuesto)

--calcular el total y mostrarlo en pantalla

```html

<!doctype html>
<html lang="en">
<head>
	<meta charset="UTF-8">
	<title>Document</title>
	
	<script>

	var base;
	var altura;
	var area;
	
	base = 5;
	altura = 7;
	area = (base * altura)/2;
	
	document.write("El área del triángulo es " + area + "<br>");	
	
	var a;
	var b;
	var h;
	
	a= 4;
	b= 8;
	h= Math.sqrt((a*a)+(b*b));
		
	document.write("El teorema de pitágoras es " + h+ "<br>");	
	
	var pi;
	var r;
	var areaCircunferencia;
	
	pi=3.1415;
	r=5;
	areaCircunferencia= pi*(r*r);
	document.write("El área de la circunferencia es " + areaCircunferencia );	
	
	</script>
	
	
</head>
<body>
	
</body>
</html>

```
