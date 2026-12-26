# Boot 1 no Galaxy S23 Ultra: relato ponto a ponto

`SM-S918B`, firmware `S918BXXSAGZK4`, OneOS 0.5.243, runtime 0.1.120 (`e4d40073cb95`), iOS 27.3 `24C69`,
`engine=ikernel`, takeover, 2026-12-26, das 13:08:59 às 14:26:39. Um único boot.

- **Relato** é o que o dono do aparelho observou. **Log** é o que está em `xnuhost.log`, `return.log` ou `dmesg`.
- Os horários do log foram convertidos do tempo de uptime e têm erro de cerca de um segundo.
- "Sem linha no log" quer dizer que não foi encontrada nas buscas feitas, não que o evento não ocorreu. O log unificado
  do iOS não foi coletado.
- Os logs brutos ficam fora do repositório, porque podem conter dados de localização.
- As issues ficam em <https://github.com/luisnovais-dev/OneiOS/issues>.

## Tempos de boot

Contados do toque em "Switch to iOS": tela de boot 4:05 (inclui o primeiro preparo do root), logo da Apple 4:22, tela
de bloqueio 5:57.

## Ponto a ponto

| # | Relato | Log | Situação | Issue |
|---|---|---|---|---|
| 1 | Home Screen alcançada | `scanout: first flip committed` | funciona | |
| 2 | Toques, gestos e S Pen sem atraso, resposta muito alta | linhas `pen: in range` com traços e pressão | funciona | |
| 3 | Ícones de Ajustes demoram na primeira vez; widgets renderizam; depois de um tempo, muito fluido | sem linha específica; SpringBoard com `uclamp.min=0 (want 768)` às 13:09:04 | parcial | [#13](https://github.com/luisnovais-dev/OneiOS/issues/13) |
| 4a | Volume e energia funcionam | keys e `speaker` | funciona | |
| 4b | Engasgo após desbloquear; elevar para despertar não funciona | sem linha no log | falha | [#11](https://github.com/luisnovais-dev/OneiOS/issues/11) |
| 5 | Rotação e brilho automático funcionam | `sensors: orientation`, `brightness` | funciona | |
| 6 | Teclado funciona | | funciona | |
| 7a | Áudio, vibração e retorno tátil funcionam | `oneios-audio: speaker` | funciona | |
| 7b | Travamento perto de 13h24, depois voltou | 13:24:13 a 13:24:27: 91 frames em 13,79 s; `AHB bus error` no `dmesg` (também no resto da sessão) | falha | [#5](https://github.com/luisnovais-dev/OneiOS/issues/5) |
| 8 | Navegação excelente (site da Apple) | `wifi: connected` | funciona | |
| 9 | Percentual de bateria confere | | funciona | |
| 10a | A interface trava um pouco ao renderizar após rotação | sem linha no log | parcial | [#13](https://github.com/luisnovais-dev/OneiOS/issues/13) |
| 10b | Lanterna com intensidade; preview em todas as câmeras; captura de tela | `camera: role 1-5 started` | funciona | |
| 10c | RAW encerra a câmera; 24 MP e telefoto não disparam | 13:44:35 e 13:46:26 `rawFileType must be present`; `RAWN guest render failed` (8) | falha | [#7](https://github.com/luisnovais-dev/OneiOS/issues/7) |
| 10d | Vídeo: modos e lentes ausentes, preview atrasado, frontal não reproduz, trava e derruba o desempenho | 13:41:34-47 `Output can't be nil`; 13:55:36 `AMediaCodec_start` lento; helper da câmera morto às 13:56:35 e 14:15:59 | falha | [#8](https://github.com/luisnovais-dev/OneiOS/issues/8) |
| 10e | Compartilhar em Fotos e panorama travam; AirDrop em branco | `0x8BADF00D` em Photos (13:35:39, 13:37:41, 13:57:28, 13:58:39) | falha | [#9](https://github.com/luisnovais-dev/OneiOS/issues/9) |
| 11 | Consumo alto e aquecimento | carcaça até 51,8 C, SoC até 91,1 C | falha | [#12](https://github.com/luisnovais-dev/OneiOS/issues/12) |
| 12 | Mapas lento; permissão de localização lenta; fuso 3 h adiantado corrigido às 14h04; posição às 14h07 | sem linha no log | parcial | [#13](https://github.com/luisnovais-dev/OneiOS/issues/13) |
| 13 | Cores erradas no Mapas (painel), captura certa | todos os swaps `BGRA` | falha | [#6](https://github.com/luisnovais-dev/OneiOS/issues/6) |
| 14 | iOS reiniciou a interface às 14h08 e voltou na tela de bloqueio | 14:08:24 SpringBoard `BLS DSM watchdog`; 14:08:07 `audiomxd` abortado | falha | [#3](https://github.com/luisnovais-dev/OneiOS/issues/3) |
| 15 | Aproximação com outro iPhone apareceu no outro aparelho | AWDL com par às 13:11:17 | funciona | |
| 16 | Face ID não funciona | sem linha no log | falha | [#11](https://github.com/luisnovais-dev/OneiOS/issues/11) |
| 17 | App Store navega em jogos e Arcade | | funciona | |
| 18 | Widget do Mapas funciona; sob carga, widgets ficam carregando | `jetsam` encerra `GeneralMapsWidget` e outros (415 linhas) | falha | [#4](https://github.com/luisnovais-dev/OneiOS/issues/4) |
| 19 | YouTube no Safari toca com áudio; interagir trava e recarrega a página | `jetsam` encerra `WebKit.WebContent` e `.GPU` | falha | [#4](https://github.com/luisnovais-dev/OneiOS/issues/4) |
| 20 | Rede celular não funciona | `baseband: disabled (opt-in in iKernel)` | desligada por padrão | [#1](https://github.com/luisnovais-dev/OneiOS/issues/1) |
| 21 | Login na App Store falha | só a injeção de `sapd-compat` em `akd` e `appstored` | falha | [#10](https://github.com/luisnovais-dev/OneiOS/issues/10) |
| 22 | Retorno com Volume + e Volume − às 14h26; Android refez o boot em 22 s | `return.outcome: inplace`; `One UI restored in place` | funciona; a confirmar se é o esperado | [#2](https://github.com/luisnovais-dev/OneiOS/issues/2) |

## Hipóteses ainda não confirmadas

- O jetsam causa os widgets carregando e a recarga no Safari (#4).
- A carga do Mapas atrasou a transição de tela apagada (#3).
- A diferença de cor está no caminho de apresentação, não na composição (#6).
