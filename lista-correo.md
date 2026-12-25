---
layout: default
title: "Newsletter de meditación zen"
description: "Suscripción por correo para recibir nuevas reflexiones, artículos y episodios de audio de Daizan Soriano."
permalink: /lista-correo/
image: /assets/daizan.jpg
---

<section class="post newsletter-page">
  <header class="section-heading">
    <p class="post-meta">Newsletter</p>
    <h1 class="post-title">Lista de correo</h1>
  </header>

  <div class="post-content">
    <form id="WebToLeadForm" action="https://caminomedio.sinergiacrm.org/index.php?entryPoint=WebToPersonCapture" method="POST" name="WebToLeadForm" target="newsletter_submit_frame" novalidate>
      <p>Esta lista de correo es un espacio sencillo para compartir reflexiones, entradas de blog y episodios del podcast que voy publicando como parte de mi práctica y enseñanza del budismo Soto Zen. Los envíos son ocasionales y puedes darte de baja cuando lo desees.</p>
      <div class="row">
        <div class="col"><label for="first_name">Nombre: </label><input name="first_name" id="first_name" type="text" autocomplete="given-name" /></div>
        <div class="col">&nbsp;</div>
        <div class="clear">&nbsp;</div>
      </div>
      <div class="row">
        <div class="col"><label for="last_name">Apellidos: <span class="required">*</span></label><input name="last_name" id="last_name" type="text" autocomplete="family-name" required="" /></div>
        <div class="col">&nbsp;</div>
        <div class="clear">&nbsp;</div>
      </div>
      <div class="row">
        <div class="col"><label for="email1">Correo electrónico: <span class="required">*</span></label><input name="email1" id="email1" type="email" autocomplete="email" required="" /></div>
        <div class="col">&nbsp;</div>
        <div class="clear">&nbsp;</div>
      </div>
      <div class="row center buttons">
        <input class="button" name="Submit" type="submit" value="Enviar" onclick="submit_form();" />
        <div class="clear">&nbsp;</div>
      </div>
      <p class="newsletter-privacy">Tus datos los trata la Comunidad Soto Zen Camino Medio solo para enviarte esta lista de correo. Puedes darte de baja cuando quieras. Más información en la <a href="{{ '/privacidad/' | relative_url }}">página de privacidad</a>.</p>
      <input name="campaign_id" id="campaign_id" type="hidden" value="00000707-e538-14d1-d6d7-6975ddfb7dd1" />
      <input name="assigned_user_id" id="assigned_user_id" type="hidden" value="00000f0b-aea0-cbf0-db07-682dc6e0639d" />
      <input name="moduleDir" id="moduleDir" type="hidden" value="Leads" />
    </form>
    <iframe name="newsletter_submit_frame" title="Envío de suscripción" style="display:none;"></iframe>
    <p id="newsletter-feedback" class="newsletter-feedback" role="status" aria-live="polite"></p>

    <div class="notranslate" style="all: initial;">&nbsp;</div>

    <script type="text/javascript">
      // STIC-custom 20211122 - jch - Avoid multiple submission
      // STIC#489
      var formHasAlreadyBeenSent = false;
      var hasSubmittedInCurrentPage = false;
      var slowTimer = null;
      var feedbackEl = document.getElementById("newsletter-feedback");
      var submitFrame = document.querySelector('iframe[name="newsletter_submit_frame"]');
      var submitButton = document.querySelector('#WebToLeadForm input[type="submit"]');
      /**
       * Prevent multiple form submissions
       *
       * @return void
       */
      function lockMultipleSubmissions(event) {
        var lastNameField = document.getElementById("last_name");
        if (lastNameField && !lastNameField.value.trim()) {
          event.preventDefault();
          if (feedbackEl) {
            feedbackEl.textContent = "Escribe tus apellidos.";
            feedbackEl.classList.add("is-visible");
          }
          lastNameField.focus();
          return;
        }
        var emailField = document.getElementById("email1");
        if (emailField && !emailField.checkValidity()) {
          event.preventDefault();
          if (feedbackEl) {
            feedbackEl.textContent = "Introduce un correo electrónico válido.";
            feedbackEl.classList.add("is-visible");
          }
          emailField.focus();
          return;
        }
        if (formHasAlreadyBeenSent) {
          console.log("Form is locked because it has already been sent.");
          event.preventDefault();
          if (feedbackEl) {
            feedbackEl.textContent = "Tu suscripción ya se está enviando.";
            feedbackEl.classList.add("is-visible");
          }
          return;
        }
        formHasAlreadyBeenSent = true;
        hasSubmittedInCurrentPage = true;
        if (submitButton) {
          submitButton.disabled = true;
          submitButton.value = "Enviando...";
        }
        if (feedbackEl) {
          feedbackEl.textContent = "Enviando suscripción...";
          feedbackEl.classList.add("is-visible");
        }
        // The CRM answers from another domain, so its result cannot be read here.
        slowTimer = window.setTimeout(function () {
          formHasAlreadyBeenSent = false;
          hasSubmittedInCurrentPage = false;
          if (submitButton) {
            submitButton.disabled = false;
            submitButton.value = "Enviar";
          }
          if (feedbackEl) {
            feedbackEl.textContent = "No hemos tenido respuesta. Comprueba tu conexión y vuelve a intentarlo.";
          }
        }, 25000);
      }
      // Attach function to event
      document.getElementById("WebToLeadForm").addEventListener("submit", lockMultipleSubmissions);
      if (submitFrame) {
        submitFrame.addEventListener("load", function () {
          if (!hasSubmittedInCurrentPage) {
            return;
          }
          window.clearTimeout(slowTimer);
          if (feedbackEl) {
            feedbackEl.textContent = "Solicitud enviada. Gracias. Desde aquí no podemos confirmar que haya llegado: si tienes dudas, escríbenos a daizansoriano@caminomedio.org.";
            feedbackEl.classList.add("is-visible");
          }
          var formEl = document.getElementById("WebToLeadForm");
          if (formEl) {
            formEl.reset();
          }
          if (submitButton) {
            submitButton.value = "Enviado";
          }
        });
      }
      // END STIC-custom
      function submit_form() {
        check_webtolead_fields();
        //document.WebToLeadForm.submit();
      }

      function check_webtolead_fields() {
        if (document.getElementById("bool_id") != null) {
          var reqs = document.getElementById("bool_id").value;
          bools = reqs.substring(0, reqs.lastIndexOf(";"));
          var bool_fields = new Array();
          var bool_fields = bools.split(";");
          nbr_fields = bool_fields.length;
          for (var i = 0; i < nbr_fields; i++) {
            if (document.getElementById(bool_fields[i]).value == "on") {
              document.getElementById(bool_fields[i]).value = 1;
            } else {
              document.getElementById(bool_fields[i]).value = 0;
            }
          }
        }
      }
    </script>
  </div>
</section>
