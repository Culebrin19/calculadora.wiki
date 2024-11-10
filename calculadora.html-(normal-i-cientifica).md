
   ### Carregar la funcio de mostrarZero quan carrega la pantalla (no funciona).
  <div class="calculadora" onload="mostrarZero()">       

### Un input per a mostrar le contingut de la calculadora per pantalla. Està disabled per a que no es pugui passar res per teclat (lletres o simbols).
    <input type="text" name="resultat" id="resultat" disabled><br><br>

### Un div per a que es mostrin els erros de la calculadora.
    <div id="errors"></div>

### Aquí tots el botons que té la calculadora, cada boto te la seva propia funcio on permet imprimir el numero per pantalla o fer els calculs.
    <br>
    <button id="seven" value="7" onclick="tractarSet()">7</button>
    <button id="eight" value="8" onclick="tractarVuit()">8</button>
    <button id="nine" value="9" onclick="tractarNou()">9</button>
    <button id="*" value="*" onclick="opcio('*')">*</button>


    <br>
    <button id="four" onclick="tractarQuatre()">4</button>
    <button id="five" onclick="tractarCinc()">5</button>
    <button id="six" onclick="tractarSis()">6</button>
    <button id="-" value="-" onclick="opcio('-')">-</button>


    <br>
    <button id="one" onclick="tractarUn()">1</button>
    <button id="two" onclick="tractarDos()">2</button>
    <button id="three" onclick="tractarTres()">3</button>
    <button id="+" value="+" onclick="opcio('+')">+</button>


    <br>
    <button id="C" onclick="esborrar()">C</button>
    <button id="0" onclick="tractarZero()">0</button>
    <button id="=" onclick="mostrarResultat()">=</button>
    <button id="/" value="/" onclick="opcio('/')">/</button>

    <br>
    <button id="esborrarNormal" onclick="esborrarUltim()">EsborrarUltim</button>

