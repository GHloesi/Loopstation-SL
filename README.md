p>Der Pan-Regler pro Channel wirkt jetzt <strong>vollständig</strong>:</p>
        <ul>
          <li><strong>Trockenes Signal</strong> läuft durch den Panner – voll nach links/rechts verschiebbar.</li>
          <li><strong>Effekte (Chorus, Echo, Hall)</strong> sind bewusst <em>nicht</em> gepant, damit der Stereoraum offen bleibt. Das ist Standard in der Studiotechnik (parallele FX-Busse sind meist zentriert).</li>
          <li><strong>Octaver (-1 Oktave)</strong> läuft <em>durch den Panner</em>, damit die tiefe Stimme dem Pan folgt.</li>
          <li>Der Panner sitzt jetzt <strong>vor</strong> dem Channel-Gain – dadurch wird auch die VU-Anzeige korrekt gepant.</li>
          <li>Fallback: Falls dein Browser <code>createStereoPanner</code> nicht unterstützt, wird ein <strong>ChannelSplitter + Gain + ChannelMerger</strong>-Konstrukt verwendet, das ebenfalls echtes Panning macht.</li>
        </ul>
        <p><strong>Anzeige:</strong> Der Pan-Wert wird neben dem Regler als <code>L 45%</code>, <code>C</code> oder <code>R 30%</code> angezeigt, mit Farbwechsel (blau = links, orange = rechts).</p>

        <h3>Projekt speichern und laden</h3>
        <ul>
          <li><strong>💾 Speichern</strong> fragt nach einem Dateinamen (Vorschlag: zuletzt gespeicherter oder geladener Name) und schreibt eine Datei <code>.lpp</code> (ältere <code>.loopproj</code>-Dateien lassen sich weiterhin laden) mit allen Spuren und Layern (16 Bit, Mono) sowie Lautstärke, Pan, EQ, Effekten, Chorus-Reglern, Raster-Einstellungen (Tempo, Takt-Sync, Einzähler), Nudge und Keyboard-Einstellungen.</li>
          <li><strong>📂 Laden</strong> ersetzt den aktuellen Stand (nach Rückfrage) und startet alle Loops synchron neu. Die Engine muss dafür entriegelt sein.</li>
          <li>Nicht gespeichert werden: Bleed-Kalibrierung (hängt von Mikro und Lautsprecher ab), Rückgängig/Wiederholen-Stapel und Mikrofon-/Keyboard-Aufnahmeschalter.</li>
          <li>Wurde mit einer anderen Abtastrate gespeichert, wird beim Laden automatisch umgerechnet.</li>
        </ul>
