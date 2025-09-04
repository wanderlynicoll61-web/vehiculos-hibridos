# vehiculos-hibridos
<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<title>Plataforma Educativa Completa</title>
<style>
body { font-family: Arial; margin: 20px; }
.hidden { display:none; }
button { margin:5px; padding:8px 12px; }
input { margin-bottom:5px; }
table { border-collapse: collapse; margin-top: 10px; }
th, td { border:1px solid black; padding:5px; text-align:center; }
.sopa { display:grid; grid-template-columns:repeat(10,30px); gap:2px; margin:10px 0;}
.sopa div { border:1px solid #ccc; width:30px; height:30px; text-align:center; line-height:30px; cursor:pointer;}
.selected { background-color:yellow;}
.enlace img { width:50px; height:50px; margin:5px; border:1px solid #ccc; cursor:pointer;}
.enlace .palabra { display:inline-block; padding:5px; border:1px solid #000; margin:3px; cursor:pointer;}
.definicion { border:1px solid #000; padding:5px; margin:3px; cursor:pointer;}
.correcto { background-color:lightgreen;}
.incorrecto { background-color:lightcoral;}
.word-list {margin-bottom:10px;}
</style>
</head>
<body>

<div id="login">
  <h2>Ingreso a Plataforma</h2>
  <input id="usuario" placeholder="Usuario"><br>
  <input id="clave" type="password" placeholder="Contraseña"><br>
  <button onclick="login()">Entrar</button>
  <p id="msg" style="color:red;"></p>
</div>

<div id="menu" class="hidden">
  <h2>Bienvenido <span id="nombre"></span></h2>
  <div id="unidadBotones"></div>
  <div id="contenido"></div>
</div>

<script>
// ---------------------- USUARIOS ----------------------
const users = [
  {user:"1", pass:"1"},
  {user:"alumno02", pass:"Alumno#02"},
  {user:"alumno03", pass:"Alumno#03"},
  {user:"admin1", pass:"Admin#123", admin:true},
  {user:"2", pass:"2", admin:true}
];
let usuarioActual = null;
let resultados = {};

// ---------------------- UNIDADES Y TEMAS ----------------------
const unidades = {
  1: {titulo:"Unidad 1: Conocimiento Básico", temas:4},
  2: {titulo:"Unidad 2: Aplicación Práctica", temas:3},
  3: {titulo:"Unidad 3: Evaluación Final", temas:1}
};

// ---------------------- SOPA DE LETRAS ----------------------
const sopaPalabras = {
  "1-1":["SOL","LUNA","ESTRELLA","PLANETA","GALAXIA","ASTRO","COMETA","METEORO","ORBITA","GRAVEDAD"],
  "1-2":["AGUA","HIELO","VAPOR","LLUVIA","NIEVE","RIO","LAGO","OCEANO","MANANTIAL","GLACIAR"],
  "1-3":["PERRO","GATO","PAJARO","CABALLO","VACA","CERDO","OVEJA","LEON","TIGRE","ELEFANTE"],
  "1-4":["ROJO","AZUL","VERDE","AMARILLO","NEGRO","BLANCO","NARANJA","MORADO","GRIS","ROSADO"],
  "2-1":["SUMA","RESTA","MULTIPLICACION","DIVISION","NUMERO","ENTERO","FRACCION","DECIMAL","PORCENTAJE","RAIZ"],
  "2-2":["MOTO","BICICLETA","AUTOMOVIL","CAMION","BARCO","AVION","TREN","HELICOPTERO","SUBMARINO","COHETE"],
  "2-3":["COMIDA","BEBIDA","FRUTA","VERDURA","CARNE","PESCADO","POSTRE","PAN","ARROZ","PASTA"],
  "3-1":["EXAMEN","EVALUACION","RESULTADO","NOTA","APROBADO","REPROBADO","TRABAJO","PROYECTO","RESPUESTA","CONOCIMIENTO"]
};

// ---------------------- ENLACE PALABRA-IMAGEN ----------------------
const enlacePalabras = {
  "1-1":[
    {palabra:"SOL", imagenCorrecta:1},{palabra:"LUNA", imagenCorrecta:2},{palabra:"ESTRELLA", imagenCorrecta:3},
    {palabra:"PLANETA", imagenCorrecta:4},{palabra:"GALAXIA", imagenCorrecta:5},{palabra:"ASTRO", imagenCorrecta:1},
    {palabra:"COMETA", imagenCorrecta:2},{palabra:"METEORO", imagenCorrecta:3},{palabra:"ORBITA", imagenCorrecta:4},
    {palabra:"GRAVEDAD", imagenCorrecta:5}
  ]
  // Agregar enlaces para todos los temas
};

// ---------------------- PALABRAS CLAVE ----------------------
const palabrasClave = {
  "1-1":[
    {palabra:"SOL", definicion:"Estrella principal del sistema solar"},
    {palabra:"LUNA", definicion:"Satélite natural de la Tierra"},
    {palabra:"ESTRELLA", definicion:"Cuerpo celeste que emite luz propia"},
    {palabra:"PLANETA", definicion:"Cuerpo que gira alrededor de una estrella"},
    {palabra:"GALAXIA", definicion:"Conjunto de estrellas y polvo"},
    {palabra:"ASTRO", definicion:"Cuerpo celeste"},
    {palabra:"COMETA", definicion:"Cuerpo de hielo y polvo que orbita el sol"},
    {palabra:"METEORO", definicion:"Cuerpo que entra en la atmósfera"},
    {palabra:"ORBITA", definicion:"Trayectoria de un cuerpo alrededor de otro"},
    {palabra:"GRAVEDAD", definicion:"Fuerza que atrae a los cuerpos"}
  ]
};

// ---------------------- CARGAR RESULTADOS ----------------------
function cargarResultados(){
  resultados = {};
  users.filter(u=>!u.admin).forEach(alumno=>{
    resultados[alumno.user] = {};
    for(let u in unidades){
      for(let t=1; t<=unidades[u].temas; t++){
        resultados[alumno.user][`${u}-${t}`] = {
          cuestionario: parseInt(localStorage.getItem(`quiz_cuestionario_${u}-${t}_${alumno.user}`)) || 0,
          sopa: parseInt(localStorage.getItem(`quiz_sopa_${u}-${t}_${alumno.user}`)) || 0,
          enlace: parseInt(localStorage.getItem(`quiz_enlace_${u}-${t}_${alumno.user}`)) || 0,
          palabras: parseInt(localStorage.getItem(`quiz_palabras_${u}-${t}_${alumno.user}`)) || 0
        };
      }
    }
  });
}
window.onload = cargarResultados;

// ---------------------- LOGIN ----------------------
function login(){
  const u=document.getElementById("usuario").value;
  const p=document.getElementById("clave").value;
  const encontrado = users.find(x=>x.user===u && x.pass===p);
  if(encontrado){
    usuarioActual = encontrado;
    document.getElementById("login").classList.add("hidden");
    document.getElementById("menu").classList.remove("hidden");
    document.getElementById("nombre").innerText = u;
    mostrarUnidades();
  }else{document.getElementById("msg").innerText="Usuario o clave incorrectos";}
}

// ---------------------- MOSTRAR UNIDADES ----------------------
function mostrarUnidades(){
  let html="";
  for(let u in unidades){ html+=`<button onclick="abrirUnidad(${u})">${unidades[u].titulo}</button>`;}
  if(usuarioActual.admin){ html+=`<button onclick="verResultados()">Ver Resultados</button>`;}
  document.getElementById("unidadBotones").innerHTML=html;
}

// ---------------------- ABRIR UNIDAD ----------------------
function abrirUnidad(n){
  let html=`<h3>${unidades[n].titulo}</h3>`;
  for(let t=1;t<=unidades[n].temas;t++){ html+=`<button onclick="abrirTema(${n},${t})">Tema ${t}</button>`;}
  document.getElementById("contenido").innerHTML=html;
}

// ---------------------- ABRIR TEMA ----------------------
function abrirTema(unidad,tema){
  document.getElementById("contenido").innerHTML=
    `<h4>${unidades[unidad].titulo} - Tema ${tema}</h4>
     <ul>
       <li><button onclick="mostrarActividad(${unidad},${tema},'cuestionario')">Cuestionario</button></li>
       <li><button onclick="mostrarActividad(${unidad},${tema},'sopa')">Sopa de Letras</button></li>
       <li><button onclick="mostrarActividad(${unidad},${tema},'enlace')">Enlace Palabra-Imagen</button></li>
       <li><button onclick="mostrarActividad(${unidad},${tema},'palabras')">Palabras Clave</button></li>
     </ul>`;
}

// ---------------------- MOSTRAR ACTIVIDAD ----------------------
function getActividad(unit,topic,tipo){
  const items=[];
  for(let i=1;i<=10;i++){ items.push({q:`${tipo} ${unit}-${topic} Pregunta ${i}`,pts:3}); }
  return items;
}

function mostrarActividad(unit,topic,tipo){
  if(usuarioActual.admin){ alert("Administradores no realizan actividades"); return; }
  const key=`${unit}-${topic}`;
  if(!resultados[usuarioActual.user]) resultados[usuarioActual.user]={};
  if(!resultados[usuarioActual.user][key]) resultados[usuarioActual.user][key]={cuestionario:0,sopa:0,enlace:0,palabras:0};
  if(resultados[usuarioActual.user][key][tipo]>0){
    document.getElementById("contenido").innerHTML=`<h4>Ya completaste esta actividad. Resultado: ${resultados[usuarioActual.user][key][tipo]} / 30</h4>`;
    return;
  }

  let html=`<h4>${tipo.toUpperCase()}</h4>`;
  if(tipo=="cuestionario"){
    const items=getActividad(unit,topic,tipo);
    items.forEach((item,i)=>{
      html+=`<p>${i+1}. ${item.q}</p>
        <input type="radio" name="q${i}" value="1"> Correcta
        <input type="radio" name="q${i}" value="0"> Incorrecta<br>`;
    });
  }
  else if(tipo=="sopa"){
    const palabras=sopaPalabras[key]||[];
    html+=`<p class="word-list">Palabras a buscar: ${palabras.join(", ")}</p>`;
    html+=`<div class="sopa">`;
    let letras=Array.from({length:100},()=>String.fromCharCode(65+Math.floor(Math.random()*26)));
    // Colocar palabras lineal (horizontal)
    palabras.forEach((pal,idx)=>{
      let row=Math.floor(Math.random()*10);
      let col=Math.floor(Math.random()*(10-pal.length));
      for(let i=0;i<pal.length;i++) letras[row*10+col+i]=pal[i];
    });
    letras.forEach((l)=>{ html+=`<div onclick="this.classList.toggle('selected')">${l}</div>`; });
    html+=`</div>`;
  }
  else if(tipo=="enlace"){
    const items=enlacePalabras[key]||[];
    html+=`<p>Selecciona la imagen correcta para cada palabra:</p>`;
    items.forEach((item,i)=>{
      html+=`<div>${item.palabra}: 
      <select id="sel${i}">
        <option value="">--Selecciona--</option>
        <option value="1">Imagen 1</option>
        <option value="2">Imagen 2</option>
        <option value="3">Imagen 3</option>
        <option value="4">Imagen 4</option>
        <option value="5">Imagen 5</option>
      </select></div>`;
    });
  }
  else if(tipo=="palabras"){
    const definiciones=palabrasClave[key]||[];
    definiciones.forEach((d,i)=>{
      html+=`<div>${d.palabra}: <select id="sel${i}">
        <option value="">--Selecciona--</option>
        <option value="${d.definicion}">${d.definicion}</option>
        <option value="incorrecta1">Def incorrecta 1</option>
        <option value="incorrecta2">Def incorrecta 2</option>
      </select></div>`;
    });
  }

  html+=`<br><button onclick="enviarActividad(${unit},${topic},'${tipo}')">Enviar</button>`;
  document.getElementById("contenido").innerHTML=html;
}

// ---------------------- ENVIAR ACTIVIDAD ----------------------
function enviarActividad(unit,topic,tipo){
  let score=0; const key=`${unit}-${topic}`;
  if(tipo=="cuestionario"){
    const items=getActividad(unit,topic,tipo);
    items.forEach((item,i)=>{
      const radios=document.getElementsByName("q"+i);
      for(let r of radios){ if(r.checked && parseInt(r.value)===1) score+=item.pts; }
    });
  }
  else if(tipo=="sopa"){
    score=Math.min(document.querySelectorAll('.sopa .selected').length*3,30);
  }
  else if(tipo=="enlace"){
    const items=enlacePalabras[key]||[];
    items.forEach((item,i)=>{
      const val=document.getElementById(`sel${i}`).value;
      if(parseInt(val)===item.imagenCorrecta) score+=3;
    });
  }
  else if(tipo=="palabras"){
    const definiciones=palabrasClave[key]||[];
    definiciones.forEach((d,i)=>{
      const val=document.getElementById(`sel${i}`).value;
      if(val==d.definicion) score+=3;
    });
  }
  resultados[usuarioActual.user][key][tipo]=score;
  localStorage.setItem(`quiz_${tipo}_${key}_${usuarioActual.user}`,score);
  document.getElementById("contenido").innerHTML=`<h4>¡Has terminado! Resultado: ${score} / 30</h4>`;
}

// ---------------------- PANEL ADMIN ----------------------
function verResultados(){
  cargarResultados();
  let html="<h3>Resultados de todos los alumnos</h3><table><tr><th>Alumno</th>";
  for(let u in unidades){ for(let t=1;t<=unidades[u].temas;t++){
    html+=`<th>U${u}-T${t} Cuest</th><th>Sopa</th><th>Enlace</th><th>Palabras</th><th>Promedio Tema</th>`;} }
  html+="<th>Promedio General</th></tr>";

  for(let alumno of users.filter(x=>!x.admin)){
    html+=`<tr><td>${alumno.user}</td>`;
    let totalGeneral=0,totalTemas=0;
    for(let u in unidades){ for(let t=1;t<=unidades[u].temas;t++){
      const key=`${u}-${t}`; const act=resultados[alumno.user][key];
      const promedioTema=((act.cuestionario+act.sopa+act.enlace+act.palabras)/4).toFixed(2);
      html+=`<td>${act.cuestionario}</td><td>${act.sopa}</td><td>${act.enlace}</td><td>${act.palabras}</td><td>${promedioTema}</td>`;
      totalGeneral+=(act.cuestionario+act.sopa+act.enlace+act.palabras)/4; totalTemas++;
    } }
    const promedioGeneral=(totalGeneral/totalTemas).toFixed(2);
    html+=`<td>${promedioGeneral}</td></tr>`;
  }
  html+="</table>";
  document.getElementById("contenido").innerHTML=html;
}
</script>
</body>
</html>
