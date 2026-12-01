# Obsyd

<div id="ok-fr">
<h2>Adresse confirmée ✓</h2>
<p><strong>Ton adresse email est bien confirmée, ton compte Obsyd est activé.</strong></p>
<p>Tu peux retourner dans l'app Obsyd et te connecter avec ton adresse email et ton mot de passe.</p>
<p>Tu peux fermer cette page.</p>
</div>

<div id="erreur-fr" style="display:none">
<h2>Ce lien n'est plus valable</h2>
<p>Il a peut-être expiré ou a déjà été utilisé.</p>
<p>Si ton adresse est déjà confirmée, retourne simplement dans l'app Obsyd et connecte-toi.</p>
<p>Sinon, inscris-toi à nouveau depuis l'app avec la même adresse pour recevoir un nouveau lien, ou écris-nous à <a href="mailto:contact@obsyd.eu">contact@obsyd.eu</a>.</p>
</div>

<div id="ok-en" style="display:none">
<h2>Email address confirmed ✓</h2>
<p><strong>Your email address is confirmed and your Obsyd account is now active.</strong></p>
<p>You can go back to the Obsyd app and log in with your email address and password.</p>
<p>You can close this page.</p>
</div>

<div id="erreur-en" style="display:none">
<h2>This link is no longer valid</h2>
<p>It may have expired or already been used.</p>
<p>If your address is already confirmed, just go back to the Obsyd app and log in.</p>
<p>Otherwise, sign up again from the app with the same address to get a new link, or email us at <a href="mailto:contact@obsyd.eu">contact@obsyd.eu</a>.</p>
</div>

<script>
  // Langue de la page : celle du téléphone (français si elle commence par « fr », anglais sinon)
  var langue = (navigator.language || 'fr').toLowerCase().indexOf('fr') === 0 ? 'fr' : 'en';
  var infos = window.location.hash + window.location.search;
  var bloc = (infos.indexOf('error') !== -1 ? 'erreur-' : 'ok-') + langue;
  ['ok-fr', 'erreur-fr', 'ok-en', 'erreur-en'].forEach(function (id) {
    document.getElementById(id).style.display = id === bloc ? 'block' : 'none';
  });
  if (langue === 'en') document.title = 'Obsyd · Email confirmed';
  if (window.location.hash) {
    history.replaceState(null, '', window.location.pathname);
  }
</script>
