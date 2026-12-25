# G-senjou no Maou — Parche de traducción al español

Parche fan **no oficial** y gratuito para la versión inglesa de PC de **The Devil on G-String** (*G-senjou no Maou*), la novela visual de AKABEiSOFT2. Traduce el juego al español. **No incluye el juego.**

**Descarga:** archivo `GString-ES-v1.0.0.zip`, disponible en la pestaña *Releases* de este repositorio.

- **Versión:** 1.0.0 (25/12/2026)
- **Estado:** traducción completa (historia principal, escenas para adultos, extras, menús y textos del sistema)
- **Idioma:** español
- **Plataforma:** Windows (Steam, versión inglesa; motor KiriKiri 2)
- **Precio:** gratis

> **Aviso de traducción:** el borrador se elaboró con ayuda de herramientas de IA y se revisó y editó después. No es una traducción humana profesional. Se ofrece tal cual, sin garantía. Las correcciones son bienvenidas.

## Requisitos

- Copia legítima de *G-senjou no Maou - The Devil on G-String* para PC en [Steam](https://store.steampowered.com/app/377670/) (versión inglesa, build actual de 2019/2020).
- Una carpeta del juego que contenga `data.xp3` y `patch.xp3`.
- Para el contenido 18+ y las escenas H hace falta el DLC 18+ instalado, que añade `patch2.xp3`.
- Este parche está pensado solo para la versión de PC en inglés. No está destinado a la versión japonesa original ni a otros ports (Android, consolas). No lo instales en una carpeta que no contenga `data.xp3` y `patch.xp3`.

## Instalación

1. Cierra el juego.
2. Haz una copia de seguridad de la carpeta `savedata` (tus partidas).
3. Localiza la carpeta de instalación. En Steam: Biblioteca → clic derecho en *G-senjou no Maou - The Devil on G-String* → Administrar → Explorar archivos locales.
4. Copia `patch3.xp3` y `patch4.xp3` en esa carpeta, junto a `data.xp3` y `patch.xp3`.
5. Inicia el juego con `g_senjou_no_maou.exe`. La interfaz y el texto deben aparecer en español.

No borres ni muevas `data.xp3`, `patch.xp3` ni `patch2.xp3`. Si ya existían un `patch3.xp3` o un `patch4.xp3` de otro parche, guarda una copia antes de reemplazarlos.

## Desinstalación

1. Cierra el juego.
2. Elimina `patch3.xp3` y `patch4.xp3` de la carpeta del juego y restaura los archivos que hubieras reemplazado.
3. Si tienes problemas con partidas antiguas, restaura tu copia de `savedata`. Las partidas creadas con el texto en inglés pueden no ser compatibles con el texto en español.

## Contenido del parche y verificación

- `patch3.xp3`: guiones traducidos, fuentes con soporte de español, textos del sistema e imágenes de la interfaz.
- `patch4.xp3`: corrección de una imagen de la interfaz. Se instala junto a `patch3.xp3`; no lo uses solo.
- `SHA256SUMS.txt`: hashes SHA-256 de ambos archivos.

Para comprobar la integridad, en la carpeta del juego y en PowerShell:

```powershell
Get-FileHash patch3.xp3, patch4.xp3 -Algorithm SHA256
```

Los hashes deben coincidir con `SHA256SUMS.txt`.

## Créditos y derechos

- Obra original: *G-senjou no Maou* / *The Devil on G-String*, desarrollada por AKABEiSOFT2. Edición inglesa de Sekai Project y sus licenciantes. Todos los derechos pertenecen a sus titulares.
- Traducción al español y archivos del parche: proyecto GString-ES.
- Proyecto de fans sin ánimo de lucro. No está afiliado, patrocinado ni aprobado por AKABEiSOFT2, Sekai Project ni los titulares de derechos.

## Condiciones de uso

- Descarga y uso gratuitos y personales.
- No vendas el parche, no lo incluyas en paquetes de pago ni lo restrinjas detrás de anuncios o muros de pago, y no lo distribuyas junto con el juego completo.
- No presentes este parche como una localización oficial.
- Si redistribuyes una versión modificada, conserva estos avisos y créditos. Las correcciones y mejoras son bienvenidas.
- Para retiradas, correcciones o contacto, abre un issue en el repositorio.

---

## English summary

Unofficial, free Spanish fan patch for the English PC release of *G-senjou no Maou - The Devil on G-String* (Steam, Windows, KiriKiri 2). Full translation of the main story, adult scenes, extras, menus and system text.

**Translation notice:** the draft was produced with AI tools and then reviewed and edited. It is not a professional human translation. Provided as-is, without warranty.

**Requirements:** a legitimate copy of *G-senjou no Maou - The Devil on G-String* on Steam (English release). For the 18+ content and H scenes you also need the 18+ DLC installed (`patch2.xp3`). For PC English release only; not for the Japanese original or other ports.

**Install:** close the game, back up `savedata`, copy `patch3.xp3` and `patch4.xp3` into the game folder next to `data.xp3` and `patch.xp3`, then launch `g_senjou_no_maou.exe`. To uninstall, delete those two files and restore anything you replaced.

This package contains no game files. Free, non-commercial fan project; not affiliated with or endorsed by AKABEiSOFT2, Sekai Project or the rights holders. All rights to the original work belong to their respective owners.
