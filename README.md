# bah.mamadou
Portfolio BTS SIO
<!DOCTYPE html>
<html lang="fr">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Portfolio - Doums</title>
<link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;600;800&family=Space+Grotesk:wght@500;700&display=swap" rel="stylesheet">
<style>
/* ===== COULEURS : changez-les ici ===== */
:root{color-scheme:dark;--fond1:#2c1227;--fond2:#2f213b;--fond3:#192235;--rose:#f957b4;--violet:#955cf0;--clair:#ffb9e2;--texte:#fff;--doux:#cfc3e0;--trait:rgba(255,255,255,.17);--verre:rgba(255,255,255,.08)}
*{box-sizing:border-box;margin:0}
html{scroll-behavior:smooth;scroll-padding-top:90px}
body{font-family:Inter,system-ui,sans-serif;color:var(--texte);line-height:1.65;background:linear-gradient(115deg,var(--fond1),var(--fond2) 50%,var(--fond3)) fixed}
body::before{content:"";position:fixed;inset:0;z-index:-1;pointer-events:none;background-image:linear-gradient(rgba(255,255,255,.035) 1px,transparent 1px),linear-gradient(90deg,rgba(255,255,255,.035) 1px,transparent 1px);background-size:74px 74px}
h1,h2,h3{font-family:"Space Grotesk",system-ui,sans-serif}
nav{position:sticky;top:0;z-index:5;width:fit-content;max-width:95%;margin:auto;display:flex;gap:32px;overflow-x:auto;white-space:nowrap;padding:20px 42px;background:rgba(19,13,31,.94);border:1px solid var(--trait);border-radius:40px;box-shadow:0 12px 30px rgba(0,0,0,.3);font-size:.9rem;font-weight:800}
nav a{color:var(--texte);text-decoration:none}
nav a:hover{color:var(--rose)}
section,header{max-width:1220px;margin:auto;padding:72px 20px}
header{min-height:calc(100vh - 70px);display:grid;grid-template-columns:1.15fr 1fr;gap:48px;align-items:center}
.pastille{display:inline-block;padding:7px 15px;border-radius:30px;border:1px solid rgba(249,87,180,.4);background:rgba(249,87,180,.13);color:var(--clair);font-size:.8rem;font-weight:800;letter-spacing:.08em;text-transform:uppercase}
h1{font-size:clamp(3.5rem,9vw,7rem);line-height:.9;letter-spacing:-.04em;margin:24px 0 30px;width:fit-content;background:linear-gradient(100deg,#fff 30%,#ffc4e8 65%,#c493ff);-webkit-background-clip:text;background-clip:text;color:transparent}
h2{font-size:2.1rem;margin-bottom:20px}
h3{margin-bottom:6px}
.titre{font-size:1.75rem;line-height:1.7}
.option{color:#dcc8ff;font-weight:600}
p,ul{margin-bottom:12px}
ul{padding-left:20px}
a{color:var(--clair)}
.doux{color:var(--doux)}
.grille{display:grid;grid-template-columns:repeat(auto-fit,minmax(240px,1fr));gap:18px;margin-top:24px}
.carte,.panneau,.image{background:var(--verre);border:1px solid var(--trait);border-radius:24px;padding:24px;box-shadow:0 18px 40px rgba(0,0,0,.2);backdrop-filter:blur(12px)}
.panneau{border-radius:40px;padding:30px;background:radial-gradient(circle at 100% 0,rgba(249,87,180,.3),transparent 45%),var(--verre)}
.panneau h2{margin:20px 0 0}
.panneau .grille{grid-template-columns:1fr 1fr;gap:16px}
.panneau .carte{padding:20px}
.panneau .carte h3{font-family:Inter,sans-serif;font-size:1.05rem}
.panneau .carte p{margin:0;font-size:.9rem;color:var(--doux)}
.btn{display:inline-block;padding:15px 25px;margin:10px 10px 0 0;border-radius:40px;border:1px solid transparent;background:linear-gradient(100deg,var(--violet),var(--rose));color:#fff;font:800 .95rem Inter,sans-serif;text-decoration:none;cursor:pointer;box-shadow:0 14px 30px rgba(249,87,180,.25)}
.btn.vide{background:var(--verre);border-color:var(--trait);box-shadow:none}
.parcours{border-left:3px solid var(--rose);padding-left:24px}
.parcours div{margin-bottom:28px}
.tags{display:flex;flex-wrap:wrap;gap:8px;margin:12px 0}
.tags span{border:1px solid var(--trait);border-radius:20px;padding:2px 11px;font-size:.85rem}
.image{text-align:center;padding:60px 20px;color:var(--doux)}
img{max-width:100%;border-radius:24px}
.defile{overflow-x:auto}
table{width:100%;border-collapse:collapse;min-width:520px;background:var(--verre)}
th,td{border:1px solid var(--trait);padding:12px;text-align:center}
th:first-child,td:first-child{text-align:left}
dialog{margin:auto;width:min(680px,92vw);max-height:85vh;background:var(--fond2);color:var(--texte);border:1px solid var(--trait);border-radius:24px;padding:30px}
dialog::backdrop{background:rgba(0,0,0,.7)}
dialog h4{margin:14px 0 4px}
footer{text-align:center;padding:24px;color:var(--doux)}
@media (max-width:850px){header{grid-template-columns:1fr}nav{gap:20px;padding:14px 22px}}
@media (max-width:480px){.panneau .grille{grid-template-columns:1fr}}
@media (prefers-reduced-motion:reduce){html{scroll-behavior:auto}}
</style>
</head>
<body>

<nav>
  <a href="#accueil">Accueil</a><a href="#apropos">À propos</a><a href="#parcours">Parcours</a>
  <a href="#experiences">Stages</a><a href="#infrastructure">Infrastructure</a><a href="#projets">Projets</a>
  <a href="#veille">Veille techno</a><a href="#competences">Compétences</a><a href="#contact">Contact</a>
</nav>

<!-- ===== ACCUEIL ===== -->
<header id="accueil">
  <div>
    <span class="pastille">Portfolio professionnel</span>
    <h1>DOUMS</h1>
    <h3 class="titre">Étudiant en BTS Services Informatiques aux Organisations</h3>
    <p class="option">Option Solutions d’Infrastructure, Systèmes et Réseaux</p>
    <p class="doux">[Votre objectif : alternance, poursuite d’études, emploi…]</p>
    <a class="btn" href="#apropos">✨ À propos de moi</a>
    <a class="btn vide" href="#parcours">💫 Voir mon parcours</a>
  </div>
  <div class="panneau">
    <span class="pastille">Mon univers IT</span>
    <h2>Domaines techniques</h2>
    <div class="grille">
    <div class="carte"><h3>🖥️ Systèmes</h3><p>Windows Server, Linux, Active Directory</p></div>
    <div class="carte"><h3>🌐 Réseaux</h3><p>TCP/IP, DHCP, VLAN, VPN</p></div>
    <div class="carte"><h3>🛡️ Cybersécurité</h3><p>Pare-feu, sauvegardes, incidents</p></div>
    <div class="carte"><h3>💻 Virtualisation</h3><p>Proxmox, VirtualBox, VM</p></div>
  </div>
</div>
</header>

<!-- ===== À PROPOS ===== -->
<section id="apropos">
  <h2>À propos de moi</h2>
  <p>Actuellement en 2ᵉ année de BTS SIO option SISR à [établissement], je m’intéresse à [vos domaines préférés].</p>
  <p>[Vos qualités, ce que vous aimez faire en informatique.]</p>
  <p>[Les compétences acquises en formation et en stage, puis votre projet professionnel.]</p>
</section>

<!-- ===== PARCOURS : copiez un bloc <div> pour ajouter une étape ===== -->
<section id="parcours">
  <h2>Mon parcours</h2>
  <div class="parcours">
    <div><p class="doux">[Année]</p><h3>[Baccalauréat]</h3><p>[Lycée, ville]. [Ce que vous y avez appris.]</p></div>
    <div><p class="doux">[Années]</p><h3>[Autre formation]</h3><p>[Établissement, ville]. [Description courte.]</p></div>
    <div><p class="doux">[Années]</p><h3>BTS SIO (SISR)</h3><p>[Établissement, ville]. Administration des systèmes et des réseaux, virtualisation, sécurité.</p></div>
  </div>
</section>

<!-- ===== STAGES ===== -->
<section id="experiences">
  <h2>Mes expériences professionnelles</h2>
  <div class="grille">
    <article class="carte">
      <p class="doux">[Dates]</p>
      <h3>Médiathèque de [ville]</h3>
      <ul><li>Gestion du parc informatique</li><li>Outils d’automatisation pour les postes multimédia</li><li>[Autre mission]</li></ul>
      <div class="tags"><span>Windows</span><span>PowerShell</span><span>Support</span></div>
      <button class="btn" data-ouvre="m-stage1">Voir une mission</button>
    </article>
    <article class="carte">
      <p class="doux">[Dates]</p>
      <h3>[Entreprise 2]</h3>
      <ul><li>[Mission 1]</li><li>[Mission 2]</li><li>[Mission 3]</li></ul>
      <div class="tags"><span>[Outil]</span><span>[Outil]</span></div>
      <button class="btn" data-ouvre="m-stage2">Voir une mission</button>
    </article>
  </div>
</section>

<!-- ===== INFRASTRUCTURE ===== -->
<section id="infrastructure">
  <h2>Infrastructure réseau sécurisée et segmentée</h2>
  <p>[Décrivez votre infrastructure : zones LAN, DMZ, WAN, services hébergés, pare-feu utilisé.]</p>
  <!-- Remplacez ce bloc par : <img src="infra.png" alt="Schéma de mon infrastructure"> -->
  <div class="image">Votre schéma réseau ici (infra.png)</div>
</section>

<!-- ===== PROJETS ===== -->
<section id="projets">
  <h2>Mes projets</h2>
  <div class="grille">
    <article class="carte">
      <h3>Serveur web sécurisé en DMZ (GSB Frais)</h3>
      <p>Apache, MariaDB, PHP et HTTPS avec une autorité de certification interne.</p>
      <div class="tags"><span>Linux</span><span>pfSense</span><span>Proxmox</span></div>
      <button class="btn" data-ouvre="m-projet1">Voir le projet</button>
    </article>
    <article class="carte">
      <h3>GLPI relié à l’Active Directory</h3>
      <p>Annuaire LDAP et déploiement de l’agent GLPI.</p>
      <div class="tags"><span>GLPI</span><span>LDAP</span><span>Active Directory</span></div>
      <button class="btn" data-ouvre="m-projet2">Voir le projet</button>
    </article>
  </div>
</section>

<!-- ===== VEILLE ===== -->
<section id="veille">
  <h2>Veille technologique : [votre sujet]</h2>
  <p><strong>[Votre problématique sous forme de question ?]</strong></p>
  <div class="grille">
    <article class="carte"><h3>[Titre de l’article]</h3><p class="doux">[Source, date]</p><p>[Résumé avec vos mots.]</p><a href="#">Lire l’article</a></article>
    <article class="carte"><h3>[Titre de l’article]</h3><p class="doux">[Source, date]</p><p>[Résumé avec vos mots.]</p><a href="#">Lire l’article</a></article>
  </div>
  <h3 style="margin-top:28px">Conclusion</h3>
  <p>[Votre réponse à la problématique.]</p>
</section>

<!-- ===== COMPÉTENCES ===== -->
<section id="competences">
  <h2>Tableau de compétences</h2>
  <p>Cochez les compétences mobilisées par chaque réalisation.</p>
  <div class="defile">
    <table>
      <tr><th>Réalisation</th><th>Gérer le patrimoine</th><th>Répondre aux incidents</th><th>Travailler en mode projet</th></tr>
      <tr><td>GSB Frais</td><td>[✓]</td><td>[✓]</td><td>[✓]</td></tr>
      <tr><td>GLPI / LDAP</td><td>[✓]</td><td>[✓]</td><td>[✓]</td></tr>
    </table>
  </div>
  <!-- Placez votre fichier Excel à côté de index.html -->
  <a class="btn" href="tableau-competences.xlsx" download>Télécharger le tableau</a>
</section>

<!-- ===== CONTACT ===== -->
<section id="contact">
  <h2>Contact</h2>
  <p>N’hésitez pas à me contacter.</p>
  <a class="btn" href="mailto:votre.email@exemple.com">Envoyer un e-mail</a>
  <a class="btn vide" href="https://www.linkedin.com/" target="_blank" rel="noopener">Voir mon LinkedIn</a>
</section>

<!-- ===== FENÊTRES DE DÉTAIL ===== -->
<dialog id="m-stage1">
  <h2>[Titre de la mission]</h2>
  <h4>Contexte</h4><p>[Où, pourquoi ?]</p>
  <h4>Réalisation</h4><p>[Ce que vous avez fait.]</p>
  <h4>Compétences développées</h4><p>[Liste]</p>
  <h4>Bilan</h4><p>[Ce que vous avez appris.]</p>
  <form method="dialog"><button class="btn">Fermer</button></form>
</dialog>
<dialog id="m-stage2">
  <h2>[Titre de la mission]</h2>
  <h4>Contexte</h4><p>[À compléter]</p>
  <h4>Réalisation</h4><p>[À compléter]</p>
  <h4>Bilan</h4><p>[À compléter]</p>
  <form method="dialog"><button class="btn">Fermer</button></form>
</dialog>
<dialog id="m-projet1">
  <h2>Serveur web sécurisé en DMZ</h2>
  <h4>Objectif</h4><p>[À compléter]</p>
  <h4>Réalisation</h4><p>[À compléter]</p>
  <h4>Résultats et tests</h4><p>[À compléter]</p>
  <form method="dialog"><button class="btn">Fermer</button></form>
</dialog>
<dialog id="m-projet2">
  <h2>GLPI relié à l’Active Directory</h2>
  <h4>Objectif</h4><p>[À compléter]</p>
  <h4>Réalisation</h4><p>[À compléter]</p>
  <h4>Résultats et tests</h4><p>[À compléter]</p>
  <form method="dialog"><button class="btn">Fermer</button></form>
</dialog>

<footer>© 2026 Doums</footer>

<script>
document.querySelectorAll('[data-ouvre]').forEach(function(bouton){
  bouton.addEventListener('click', function(){
    document.getElementById(bouton.dataset.ouvre).showModal();
  });
});
</script>
</body>
</html>
