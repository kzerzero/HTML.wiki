<style type="text/css"> 
  
.button { 
  position: relative; 
  background-color: #283878; 
  border: none; 
  font-size: 28px; 
  color: #FFFFFF; 
  padding: 20px; 
  width: 100%; 
  text-align: center; 
  -webkit-transition-duration: 0.4s; /* Safari */ 
  transition-duration: 0.4s; 
  text-decoration: none; 
  overflow: hidden; 
  cursor: pointer; 
} 
  
.button:after { 
  content: ""; 
  background: #f1f1f1; 
  display: block; 
  position: absolute; 
  padding-top: 300%; 
  padding-left: 350%; 
  margin-left: -20px !important; 
  margin-top: -120%; 
  opacity: 0; 
  transition: all 0.8s 
} 
  
.button:active:after { 
  padding: 0; 
  margin: 0; 
  opacity: 1; 
  transition: 0s 
} 
  
</style> 
  
<script type="text/javascript"> 
  
function Href(id){ 
    if (id == "0") { 
        document.getElementById('enlace').href="https://www.nuskin.com/content/nuskin/en_US/signup/brand-affiliate.html"; 
        var button = document.getElementById('buttonx'); 
        button.innerText = button.textContent = 'Sponsoring Brand Affiliate ID: CL0079229'; 
        } 
    if (id == "1") { 
        document.getElementById('enlace').href="https://www.nuskin.com/content/nuskin/de_DE/signup/welcome/brand-affiliate.html"; 
        var button = document.getElementById('buttonx'); 
        button.innerText = button.textContent = '*ID-Nr. des Sponsors: CL0079229'; 
        } 
    if (id == "2") { 
        document.getElementById('enlace').href="https://www.nuskin.com/content/nuskin/en_US/signup/brand-affiliate.html"; 
        var button = document.getElementById('buttonx'); 
        button.innerText = button.textContent = 'Sponsoring Brand Affiliate ID: CL0079229'; 
        } 
    if (id == "3") { 
        document.getElementById('enlace').href="https://www.nuskin.com/content/nuskin/it_IT/signup/welcome/brand-affiliate.html"; 
        var button = document.getElementById('buttonx'); 
        button.innerText = button.textContent = '*ID dello sponsor: CL0079229'; 
        } 
    if (id == "4") { 
        document.getElementById('enlace').href="https://www.nuskin.com/content/nuskin/ru_UA/signup/welcome/brand-affiliate.html"; 
        var button = document.getElementById('buttonx'); 
        button.innerText = button.textContent = '*Идентификационный номер Спонсора: CL0079229'; 
        } 
    if (id == "5") { 
        document.getElementById('enlace').href="https://www.nuskin.com/content/nuskin/ro_RO/signup/welcome/brand-affiliate.html"; 
        var button = document.getElementById('buttonx'); 
        button.innerText = button.textContent = '*ID-ul Brand Affiliate sponsor: CL0079229'; 
        } 
} 
</script> 
  
<select id="sel-country" onClick="Href(this.value);" > 
        <option value="0">--Please select your country--</option> 
    <option value="1">Alemania - Deutsch</option> 
        <option value="2">Estados Unidos - English</option> 
    <option value="3">Italia - Italiano</option> 
    <option value="4">Ucrania - Русский</option> 
    <option value="5">Rumania - Română</option> 
</select> 
<p> 
  
<a id="enlace" href=http://www.google.com target=_blank><button id="buttonx" type="button" class="button"> 
Sponsoring Brand Affiliate ID: CL0079229</button></a>   