# parndt.dev

Ein interaktives Portfolio mit räumlicher Navigation, animierten Geräten und einer modularen 3D-Umgebung.

**Live:** [parndt.dev](https://parndt.dev)

## Die Umgebung

- **Board** – interaktives Raster für Simulationen und Spiele
- **Console** – animierte Cartridge-Konsole, Anwendungen folgen
- **PC** – animierter Tower, Anwendungen folgen

### Board-Anwendungen

| Anwendung | Beschreibung |
| --- | --- |
| Game of Life | Zellularautomat mit editierbaren Startfeldern, Seeds und einstellbarem Tempo |
| Snake | Klassisches Rasterspiel mit drei Schwierigkeitsstufen und individuellen Einstellungen |
| Shift | Endlosspiel mit prozeduralen Strecken, steigender Geschwindigkeit und Hindernissen |

## Bedienung

Wähle ein Gerät und anschließend eine Anwendung. Die Navigation funktioniert per Maus, Touch und Tastatur.

| Taste | Funktion |
| --- | --- |
| `←` / `→` | Auswahl wechseln |
| `Enter` | Auswahl öffnen |
| `Esc` | Menü schließen oder zurück |
| `H` | HUD ein- oder ausblenden |
| `C` | Kamera und Zoom öffnen |
| `Leertaste` | Spiel oder Simulation starten und pausieren |

Die weiteren Spieltasten und Einstellungen stehen in der jeweiligen Anwendung. Bestwerte werden lokal im Browser gespeichert.

## Technik

- Three.js und WebGL 2 für die 3D-Darstellung
- Software-Renderer als Ausweichlösung ohne WebGL 2
- Modulare Board-, Navigations- und Spielkomponenten
- Eigenständig ausführbarer HTML-Produktionsbuild
- Hosting über GitHub Pages

Die veröffentlichte `index.html` enthält die für den Betrieb benötigten Ressourcen. Sie lässt sich auch lokal im Browser öffnen.

## Versionsstand

**v0.4.1** – Interaktive Portfolio-Umgebung mit Game of Life, Snake und Shift sowie anpassbarer Shift-Geschwindigkeit.

## Autor

[9AcE4](https://github.com/9AcE4)
