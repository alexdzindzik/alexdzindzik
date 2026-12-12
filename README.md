<div align="center">

# Alessandro Dzindzik

**Systems & Windows Developer · Game Preservation · IT Automation**  
*Desenvolvedor Windows & Sistemas · Preservação de Jogos · Automação de TI*

![Rust](https://img.shields.io/badge/Rust-000000?style=flat-square&logo=rust&logoColor=white)
![C](https://img.shields.io/badge/C-00599C?style=flat-square&logo=c&logoColor=white)
![PowerShell](https://img.shields.io/badge/PowerShell-5391FE?style=flat-square&logo=powershell&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Windows](https://img.shields.io/badge/Windows-0078D6?style=flat-square&logo=windows&logoColor=white)
![OpenGL](https://img.shields.io/badge/OpenGL-5586A4?style=flat-square&logo=opengl&logoColor=white)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/alessandro-dzindzik/)

[English](#-about-me) · [Português (BR)](#-sobre-mim) · [Projects / Projetos](#-featured-projects--projetos-em-destaque) · [Tech Stack](#-technical-skills--competências-técnicas)

</div>

---

## 🇺🇸 About Me

I build **low-level Windows fixes, game preservation tools, desktop utilities, and IT support automation** using **Rust, C, PowerShell, and Python**.

- **Game Preservation & Modding:** Non-invasive drop-in DLL proxies (`dinput.dll` / `dinput8.dll`), framerate & physics patches, widescreen/HUD fixes, and OpenGL improvements for classic PC games on Windows 10/11.
- **Desktop & Gaming Utilities:** Fast native apps with a strong focus on safety (visual Dry-Run, automatic backups, and 1-click Rollback) and clean UX.
- **IT Support & Windows Automation:** Practical GUI tools that turn repetitive Windows diagnostics and printer/spooler troubleshooting into one-click workflows.

## 🇧🇷 Sobre Mim

Desenvolvo **correções de baixo nível para Windows, ferramentas de preservação de jogos, utilitários desktop e automações para suporte de TI** utilizando **Rust, C, PowerShell e Python**.

- **Preservação de Jogos & Modding:** Proxies de DLL não invasivos (`dinput.dll` / `dinput8.dll`), patches de framerate e física, suporte a widescreen/HUD em HD e melhorias OpenGL para jogos clássicos de PC no Windows 10/11.
- **Utilitários Desktop & Gaming:** Aplicativos nativos rápidos com foco em segurança (prévia visual *Dry-Run*, backup automático e *Rollback* em 1 clique) e boa experiência de uso.
- **Suporte de TI & Automação Windows:** Ferramentas gráficas práticas para transformar diagnósticos repetitivos de Windows, spooler e impressoras em fluxos rápidos e confiáveis.

---

## 🚀 Featured Projects / Projetos em Destaque

| Project / Projeto | Stack | Release | Description / Descrição |
| :--- | :--- | :---: | :--- |
| [**bblit2-fix**](https://github.com/alexdzindzik/bblit2-fix) | `C` `OpenGL` `Win32` | [![Release](https://img.shields.io/github/v/release/alexdzindzik/bblit2-fix?style=flat-square&label=v)](https://github.com/alexdzindzik/bblit2-fix/releases/latest) | **EN:** Drop-in `dinput.dll` fix for *Bugs Bunny & Taz: Time Busters* on Windows 10/11 (widescreen, smooth high-refresh motion, AA, HD font/HUD, Xbox gamepad).<br>**PT:** Correção via `dinput.dll` único para *Pernalonga e Taz: O Furacão do Tempo* no Windows 10/11, sem alterar os arquivos do jogo. |
| [**okami-hd-60fps**](https://github.com/alexdzindzik/okami-hd-60fps) | `Rust` `Win32` `dinput8` | [![Release](https://img.shields.io/github/v/release/alexdzindzik/okami-hd-60fps?style=flat-square&label=v)](https://github.com/alexdzindzik/okami-hd-60fps/releases/latest) | **EN:** Native 60 FPS mod for *Okami HD* (Steam) with physics, VFX & pot fixes plus Motion Blur and Bloom removal.<br>**PT:** Mod nativo de 60 FPS em Rust para *Okami HD* (Steam) com correções de física/VFX e remoção de Motion Blur e Bloom. |
| [**Xiso-xbox**](https://github.com/alexdzindzik/Xiso-xbox) | `Rust` `egui` `xdvdfs` | [![Release](https://img.shields.io/github/v/release/alexdzindzik/Xiso-xbox?style=flat-square&label=v)](https://github.com/alexdzindzik/Xiso-xbox/releases/latest) | **EN:** Xbox XISO/XDVDFS disc image extractor, explorer, creator, and converter with a pure Rust GUI.<br>**PT:** Extrator, explorador, criador e conversor de imagens Xbox XISO/XDVDFS com interface gráfica em Rust puro. |
| [**SteamArt-Forge**](https://github.com/alexdzindzik/SteamArt-Forge) | `Windows` `SteamGridDB` | [![Release](https://img.shields.io/github/v/release/alexdzindzik/SteamArt-Forge?style=flat-square&label=v)](https://github.com/alexdzindzik/SteamArt-Forge/releases/latest) | **EN:** Windows desktop app that audits Steam libraries and fixes missing or blurry covers via SteamGridDB with Dry-Run, backup & 1-click Rollback.<br>**PT:** App desktop para auditar bibliotecas Steam e corrigir capas ausentes/borradas via SteamGridDB com Dry-Run e Rollback. |
| [**ferramenta-impressoras**](https://github.com/alexdzindzik/ferramenta-impressoras) | `PowerShell` `WinForms` `IPP` | [![Release](https://img.shields.io/github/v/release/alexdzindzik/ferramenta-impressoras?style=flat-square&label=v)](https://github.com/alexdzindzik/ferramenta-impressoras/releases/latest) | **EN:** PowerShell GUI utility for IT support: printer IP discovery, spooler reset, ghost driver cleanup, and automated IPP reinstall.<br>**PT:** Ferramenta gráfica em PowerShell para suporte de TI: descoberta de IP, limpeza de spooler, remoção de drivers fantasmas e reinstalação IPP. |

---

## 🛠️ Technical Skills / Competências Técnicas

- **Languages / Linguagens:** Rust, C, PowerShell, Python, Batch / Shell
- **Systems & Low-Level / Sistemas & Baixo Nível:** Win32 API, DLL Proxying (`dinput.dll`, `dinput8.dll`), Reverse Engineering, Memory Patching, OpenGL
- **Desktop & IT / Desktop & Suporte de TI:** `egui` / `eframe`, PowerShell WinForms, REST APIs (SteamGridDB), Windows Registry / Print Spooler / IPP Administration, Git & GitHub Releases
