<style>
  .nd-wrap{
    max-width: 980px;
    margin: 0 auto;
    padding: 8px 0 24px;
    color: #E8ECF2;
    font-family: "Inter Tight", system-ui, -apple-system, Segoe UI, Roboto, sans-serif;
    line-height: 1.55;
  }
  .nd-hero{
    background: #121722;
    border: 1px solid #232B3A;
    border-radius: 16px;
    padding: 24px;
    margin-bottom: 16px;
  }
  .nd-top{
    display: flex;
    align-items: center;
    gap: 14px;
    margin-bottom: 14px;
    flex-wrap: wrap;
  }
  .nd-avatar{
    width: 56px;
    height: 56px;
    border-radius: 50%;
    border: 1px solid #232B3A;
    object-fit: cover;
  }
  .nd-hero h1{
    margin: 0;
    font-size: 30px;
    line-height: 1.05;
    letter-spacing: -0.03em;
    color: #E8ECF2;
  }
  .nd-badges{
    margin: 0 0 12px;
  }
  .nd-badge{
    display: inline-block;
    font-family: "IBM Plex Mono", ui-monospace, monospace;
    font-size: 11.5px;
    font-weight: 600;
    padding: 4px 10px;
    border-radius: 999px;
    margin: 0 6px 8px 0;
    border: 1px solid #232B3A;
    background: #161C29;
    color: #8B95A7;
  }
  .nd-badge.accent{
    color: #F6D7CD;
    border-color: #5A2A1E;
    background: #2A1611;
  }
  .nd-badge.blue{
    color: #A8C8FF;
    border-color: #23407A;
    background: #101F3A;
  }
  .nd-badge.ok{
    color: #9FE3BF;
    border-color: #1E5A3A;
    background: #0E2A1A;
  }
  .nd-hero .nd-lead{
    color: #E8ECF2;
    font-size: 16px;
    margin: 0 0 12px;
  }
  .nd-hero p{
    color: #8B95A7;
    font-size: 15px;
    margin: 0;
  }
  .nd-now{
    margin-top: 14px;
    padding-top: 12px;
    border-top: 1px solid #232B3A;
    font-family: "IBM Plex Mono", ui-monospace, monospace;
    font-size: 12.5px;
    color: #8B95A7;
  }
  .nd-now b{ color: #E0461F; }

  .nd-metrics{
    display: grid;
    grid-template-columns: repeat(4, minmax(0, 1fr));
    gap: 12px;
    margin: 16px 0;
  }
  .nd-metric{
    background: #121722;
    border: 1px solid #232B3A;
    border-radius: 12px;
    padding: 16px;
  }
  .nd-metric b{
    display: block;
    font-family: "IBM Plex Mono", ui-monospace, monospace;
    font-size: 24px;
    color: #E8ECF2;
    line-height: 1;
    margin-bottom: 6px;
  }
  .nd-metric span{
    font-size: 12px;
    color: #8B95A7;
  }

  .nd-section{
    background: #121722;
    border: 1px solid #232B3A;
    border-radius: 16px;
    padding: 20px 22px;
    margin-bottom: 14px;
  }
  .nd-section h3{
    margin: 0 0 12px;
    font-size: 18px;
    letter-spacing: -0.02em;
    color: #E8ECF2;
    padding-bottom: 8px;
    border-bottom: 1px solid #232B3A;
  }
  .nd-section ul{
    margin: 0;
    padding-left: 18px;
  }
  .nd-section li{
    color: #8B95A7;
    margin-bottom: 10px;
    font-size: 14.5px;
  }
  .nd-section li strong{
    color: #E8ECF2;
  }

  .nd-chips{
    display: flex;
    flex-wrap: wrap;
    gap: 8px;
    margin-top: 4px;
  }
  .nd-chip{
    font-family: "IBM Plex Mono", ui-monospace, monospace;
    font-size: 12px;
    padding: 6px 10px;
    border-radius: 999px;
    background: #161C29;
    border: 1px solid #232B3A;
    color: #8B95A7;
  }

  .nd-links{
    margin: 0;
    padding-left: 18px;
  }
  .nd-links li{
    margin-bottom: 6px;
  }
  .nd-links a{
    color: #2459C9;
    font-family: "IBM Plex Mono", ui-monospace, monospace;
    font-size: 13px;
    text-decoration: none;
  }
  .nd-links a:hover{
    text-decoration: underline;
  }
  .nd-cta{
    margin-top: 12px;
    color: #8B95A7;
    font-size: 13.5px;
  }
  @media(max-width: 720px){
    .nd-metrics{ grid-template-columns: repeat(2, minmax(0,1fr)); }
    .nd-hero h1{ font-size: 24px; }
  }
</style>

<div class="nd-wrap">

  <div class="nd-hero">
    <div class="nd-top">
      <img class="nd-avatar" src="https://github.com/kibi-sigz.png?size=120" alt="Ndomele Buhilya">
      <h1>Ndomele Buhilya</h1>
    </div>

    <div class="nd-badges">
      <span class="nd-badge ok">Field-tested UAS</span>
      <span class="nd-badge accent">RF / SDR</span>
      <span class="nd-badge blue">GNSS / RTK / PPK</span>
      <span class="nd-badge">Embedded Systems</span>
      <span class="nd-badge">Space Systems</span>
      <span class="nd-badge ok">Open to collaborations</span>
    </div>

    <p class="nd-lead"><strong>Field-tested UAS systems, RF/SDR, embedded systems, GNSS/RTK/PPK, and space systems.</strong></p>
    <p>I work at the intersection of field-proven unmanned aviation, RF/SDR, embedded electronics, and space systems. Background in Computer Engineering &amp; IT with GIS/geospatial. Currently studying Rocket Complexes &amp; Cosmonautics in Russia, specializing in nanosatellites and small spacecraft.</p>

    <div class="nd-now">
      <b>NOW:</b> Russia aerospace studies · GNSS/RF prototypes · AeroBot 2027 · building field-testable UAS payloads
    </div>
  </div>

  <div class="nd-metrics">
    <div class="nd-metric"><b>1,000+</b><span>field hours</span></div>
    <div class="nd-metric"><b>3</b><span>countries: TZ, ZM, FI</span></div>
    <div class="nd-metric"><b>CubeOrange</b><span>Pixhawk &amp; CUAV P8</span></div>
    <div class="nd-metric"><b>AeroBot</b><span>2027 participant</span></div>
  </div>

  <div class="nd-section">
    <h3>What I’ve done</h3>
    <ul>
      <li><strong>Tukutech (Tanzania &amp; Zambia) — UAS Integration &amp; Field Operations Engineer:</strong> Assembled and integrated fixed-wing survey UAS. Performed avionics, telemetry, data logger with fluxgate magnetometer hardware integration, parameter tuning, mission planning, and flew hours of autonomous test missions in Bagamoyo. Conducted geophysical surveys in mineralized prominent regions of Tanzania and Zambia (Zanifi).</li>
      <li><strong>Finland training:</strong> Trained on UAS/autonomous system mission planning and pre-processing software for large-scale aerial survey pipelines.</li>
      <li><strong>Field lab &amp; maintenance:</strong> Maintained UAS systems, battery management/monitoring, diagnosed power/avionics issues.</li>
      <li><strong>GNSS / RF prototyping:</strong> Built a Raspberry Pi + u-blox ZED-F9P + RTL-SDR GNSS/RF data acquisition platform (NMEA parsing, fix validation, HDOP/satellite monitoring, timestamped CSV logging, RF spectrum scanning).</li>
      <li><strong>Embedded / IMU:</strong> Wrote raw I2C register drivers for MPU6050 and HW-579 (ITG3200, ADXL345, HMC5883L), implemented complementary filters, and studied DMP firmware loading, EKF, Jacobians, and cascaded PID loops.</li>
      <li><strong>Competitions:</strong> Participated in AeroBot 2027 UAV competition (Russia).</li>
    </ul>
  </div>

  <div class="nd-section">
    <h3>What I’m doing now</h3>
    <ul>
      <li>Studying <strong>Rocket Complexes &amp; Cosmonautics → nanosatellites &amp; small spacecraft</strong> in Russia.</li>
      <li>Building embedded/RF/GNSS prototypes and studying GNC, sensor fusion, and ground-segment architecture.</li>
      <li>Preparing for autonomous UAS payloads, GNSS/RTK services, and <strong>nanosatellite space/ground systems for African use cases</strong>.</li>
    </ul>
  </div>

  <div class="nd-section">
    <h3>Focus areas</h3>
    <div class="nd-chips">
      <span class="nd-chip">RF / SDR</span>
      <span class="nd-chip">Embedded systems</span>
      <span class="nd-chip">GNSS / RTK / PPK</span>
      <span class="nd-chip">GNC / state estimation</span>
      <span class="nd-chip">UAS field operations</span>
      <span class="nd-chip">Nanosatellite ground segments</span>
      <span class="nd-chip">GIS / geospatial data</span>
    </div>
  </div>

  <div class="nd-section">
    <h3>Links</h3>
    <ul class="nd-links">
      <li>Portfolio: <a href="https://kibi-sigz.github.io">https://kibi-sigz.github.io</a></li>
      <li>GitHub: <a href="https://github.com/kibi-sigz">https://github.com/kibi-sigz</a></li>
      <li>Email: <a href="mailto:ndomelebuhilya10@gmail.com">ndomelebuhilya10@gmail.com</a></li>
    </ul>
    <p class="nd-cta">Open to field-test pilots, UAS integration, GNSS/RTK prototyping, and nanosatellite ground-segment collaboration.</p>
  </div>

</div>
