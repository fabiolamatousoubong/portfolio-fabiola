<template>
  <div class="container simple-page">
    <div class="card simple-card">

      <h1>Profil</h1>

      <!-- Photo -->
      <div style="margin-bottom: 20px;">
<img
          src="/1653910996563.jpg"
          alt="Profilbild"
          style="width: 150px; border-radius: 50%;"
        />
      </div>

      <!-- Description -->
      <p>
        Ich bin eine motivierte Softwareentwicklerin mit Schwerpunkt auf Webentwicklung,
        modernen Technologien und Softwarequalität. Ich habe Erfahrung in der Entwicklung
        von Webanwendungen sowie in der Arbeit an Forschungsprojekten.
      </p>

      <p>
        Während meines Studiums und meiner beruflichen Tätigkeiten konnte ich meine
        Kenntnisse in JavaScript, TypeScript, Angular und Node.js vertiefen.
        Besonders interessiere ich mich für saubere Architektur, CI/CD und automatisierte Tests.
      </p>

      <!-- Contact -->
      <div style="margin-top: 20px;">
        <p><strong>📍 Ort:</strong> Berlin</p>
        <p><strong>📧 Email:</strong> fabiolamatou@gmail.com</p>
        <p><strong>📞 Telefon:</strong> +49 178 8251276</p>

        <p>
          <strong>🔗 LinkedIn:</strong>
          <a 
            href="https://www.linkedin.com/in/syntcha-fabiola-matou-soubong/" 
            target="_blank"
            style="color: #1f2f6b; font-weight: bold;"
          >
            Profil ansehen
          </a>
        </p>
      </div>

    </div>
  </div>
</template>

<style scoped>
.simple-page { padding: 40px 0 56px; }

.simple-card { 
  padding: 28px; 
  text-align: center;
}

.simple-card h1 { 
  color: var(--primary); 
  margin-bottom: 20px;
}

.simple-card p { 
  color: var(--muted); 
  line-height: 1.6;
}
</style>