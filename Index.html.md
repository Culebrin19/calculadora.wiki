
      <button id="moureHistorial" onclick="goBack()">Historial enrere</button>     // mostra el boto per a poder enrere en l'historial, ho fa ja que crida a la funcio goBack()
      <li><a href="./index.html">Index</a></li>
      <li><a href="html/calculadora.html">Calculadora</a></li>
      <li><a href="html/calculadoraCientifica.html">Calculadora Cientifica</a></li>
      <li><a href="html/informacio.html">Informacio</a></li>
      <button id="moureHistorial" onclick="goForward()">Historial endavant</button>   // al igual que el boto de poder tirar enrere, 
                                                                                       este permet poder anar endavant en el historial

      

      <label for="nom">Fica tel teu nom</label><br>
      <input type="text" id="nom" name="nom"><br>
      <label for="tipusCalculadora">Selecciona la calculadora que vols</label><br>
      <input type="text" id="tipusCalculadora" name="tipusCalculadora" placeholder="normal o cientifica">
      <button type="button" onclick="mostrar()">Enviar</button>    // Mostra el formulari que es llegirà un cop es faci click al boto, 
                                                                   i se li passa el nom d'usuari i el tipus de calculadora (normal, cientifica)




