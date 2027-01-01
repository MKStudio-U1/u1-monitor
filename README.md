# U1 Monitor · MK Studio

Independent tactile dashboard for the Snapmaker U1 • Stream Deck for Windows

![U1 Monitor distribution candidate — simulated preview](overview-en.png)

[Real hardware demonstration](https://youtu.be/6Dd1eKkq0JQ) · [Support site / Web de soporte](https://mkstudio-u1-monitor-support.curvedchina512.chatgpt.site/) · [Project entry / Proyecto](https://forum.snapmaker.com/t/u1-monitor-stream-deck-controls-for-u1/45545)

## English

I built U1 Monitor so I could monitor my printer and access everyday controls without constantly switching between applications. It communicates with a compatible U1 over your trusted local network using Moonraker/Klipper, without requiring firmware modifications or a cloud relay.

- Four toolheads, heated bed, filament status, print progress, ETA and printer alerts.
- State-aware and confirmed heating, homing, movement, pause/resume and cancel controls; read-only preparation-stage diagnostics.
- Camera snapshots, configurable mosaics, light and optional completion chime.
- Eight languages and dark, light and high-contrast themes.
- Stream Deck Mobile Free and Pro layouts; expanded hardware compatibility in development.

**Development status (1 January 2027):** 1.9.2.14 is a private unified candidate, not an available public release. The original demonstration shows the earlier 1.5.0.1 prototype on real hardware. The Elgato build was updated on the creator's Windows setup without interrupting an active print; automated tests passed. Clean-install physical acceptance and Marketplace review remain pending. The intended Elgato release is free; no installer or source code is published here. Companion (0.3.13, core 1.9.2.14), Mars and MiraBox (1.9.2.14) remain private betas pending additional physical validation.

## Español

Creé U1 Monitor para consultar mi impresora y acceder a los controles habituales sin cambiar continuamente de aplicación. Se comunica con una U1 compatible a través de la red local de confianza mediante Moonraker/Klipper, sin modificar el firmware ni depender de la nube.

- Cuatro cabezales, cama, estado de filamento, progreso, tiempo estimado y avisos.
- Controles condicionados por el estado y confirmaciones para temperatura, referenciado de ejes, movimiento, pausa/reanudación y cancelación; diagnóstico de las fases de preparación en solo lectura.
- Capturas de cámara, mosaicos, luz y aviso sonoro opcional.
- Ocho idiomas y temas oscuro, claro y alto contraste.
- Diseños para Stream Deck Mobile Free y Pro; otras compatibilidades en desarrollo.

**Estado (1 de enero de 2027):** 1.9.2.14 es un candidato privado unificado, no una versión pública disponible. La demo original muestra el prototipo anterior 1.5.0.1 en hardware real. La versión Elgato se actualizó en el equipo Windows del creador sin interrumpir una impresión activa y superó las pruebas automáticas. Quedan pendientes la aceptación física de instalación limpia y la revisión de Marketplace. La publicación prevista para Elgato será gratuita; aquí no se ofrecen instaladores ni código fuente. Companion (0.3.13, núcleo 1.9.2.14), Mars y MiraBox (1.9.2.14) continúan como betas privadas pendientes de validación física adicional.

![Vista del panel — render simulado](overview-es.png)

## Documentation / Documentación

- [User guide and Wiki / Manual de usuario y wiki](https://github.com/MKStudio-U1/u1-monitor/wiki)
- [Compatibility and status / Compatibilidad y estado](COMPATIBILITY.md)
- [Safety, privacy and support / Seguridad, privacidad y soporte](SUPPORT.md)
- [Development notes / Notas de desarrollo](CHANGELOG.md)

## Interface preview / Vista previa

[Open the alternative interface gallery / Abrir la galería alternativa](https://mkstudio-u1-monitor-support.curvedchina512.chatgpt.site/) if the GitHub image CDN is unreachable. / Si no se ven las imágenes de GitHub, consulta la galería de la web de soporte.

These historical 1.9.2.11 previews are synthetic software renders, not photographs or evidence of hardware acceptance. / Estas vistas históricas de 1.9.2.11 son renderizados con datos sintéticos, no fotografías ni evidencia de aceptación física.

| Desktop / Escritorio | Filament / Filamento |
|---|---|
| ![Monitor](monitor-en.png) | ![Filament](filament-en.png) |
| ![Monitor en español](monitor-es.png) | ![Filamento](filament-es.png) |

| Mobile / Móvil | Themes / Temas |
|---|---|
| ![Mobile](mobile-en.png) | ![Themes](themes-en.png) |
| ![Móvil](mobile-es.png) | ![Temas](themes-es.png) |

## Snapmaker Innovation Fund

U1 Monitor (#45545) is entered in the Cash Fund. The initial entry and real-hardware demo are unchanged; later development is not part of that submission. If you genuinely find the original project useful, explore the [official voting gallery](https://app.easypromosapp.com/gallery/3055899/426629/810812945?lc=eng) and choose ten projects you truly value. One ballot per verified voter. Voting closes January 3, 2027, 23:59 UTC (January 4, 00:59 CET).

U1 Monitor (#45545) participa en el Cash Fund. La candidatura original y la demo se mantienen intactas; los avances posteriores no forman parte de aquella presentación. Si te parece útil, explora la [galería oficial de votación](https://app.easypromosapp.com/gallery/3055899/426629/810812945?lc=eng) y elige las diez propuestas que realmente valores. Una papeleta por persona verificada. Cierre: 4 de enero de 2027 a las 00:59 CET.

## About / Autoría

Created by Àlex Mauri · MK Studio. I defined the workflows, directed the interface and tested the hardware with AI-assisted development. This repository contains public documentation only, not the plugin's source code or private beta packages.

Software independent of Snapmaker and Elgato. The Snapmaker name and logo in U1 Monitor and its Elgato Marketplace listing identify compatibility only, with permission. No official endorsement, certification or affiliation is implied. Other names and trademarks belong to their respective owners.

Copyright © 2026 MK Studio. All rights reserved. No open-source software license is granted by this repository.