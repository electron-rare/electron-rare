# Clément Saillant · L’Électron Rare

[English](#english) · [Bancs de test / Test benches](https://github.com/electron-rare/hw-test-benches) · [Contact](#contact)

Quand je fais du bruit, je signe **L’Électron Fou**. Quand on me paie pour trouver d’où il vient, c’est **L’Électron Rare**.

Je conçois des cartes sous KiCad, j’écris leur firmware en C/C++ et je fabrique des bancs de test. Je travaille notamment pour le spectacle vivant, où le redémarrage en cours de représentation reste un choix artistique assez peu demandé.

### Saïborg, avec un tréma

Je suis indépendant. Ça me fait toujours marrer d’écrire ça. Je dépends d’un nombre assez indécent de gens dont je ne connais souvent que le pseudo.

C’est là que je retrouve le cyborg de [Donna Haraway][haraway]. Dans le *Manifeste cyborg*, j’aime l’ironie féministe avec laquelle elle s’attaque aux identités bien rangées. Je me sens chez moi dans les alliances par affinité, quelque part entre l’atelier, la scène et le labo. Je tiens aussi à savoir qui a fait quoi, qui a décidé de ce qu’on allait mesurer et qui se colle au dépannage.

J’utilise des IA pour chercher, coder, relire et documenter. Quand je signe un résultat, je réponds du protocole et de ce que j’en conclus. Y compris quand j’ai posé la mauvaise question.

### 67 commandes réussies. Un microcontrôleur en `HardFault`.

Sur une STM32G0316-DISCO, j’ai comparé cinq variantes d’écriture du même firmware avec deux versions de ST-LINK. Les **67 commandes** de la série ont renvoyé zéro. Après chacune des **11 écritures**, la flash et les octets d’option étaient identiques à la sauvegarde.

Avec ST-LINK v1.9.1-rc1, après effacement puis écriture simple, OpenOCD a trouvé le cœur en `HardFault` deux fois sur deux. Avec `write --reset`, il était en mode `Thread` deux fois sur deux.

La restauration avait donc réussi. J’ai eu le mauvais goût de demander aussi au processeur comment il allait.

[Protocole et limites][rc] · [État du cœur][core] · [Empreintes des mémoires][sha]

### Contributions fusionnées

**ST-LINK · C, USB, GDB** — Deux correctifs intégrés à `testing` le 27 décembre 2026. Essais sur une NUCLEO-F070RB avec son ST-LINK/V2-1, sous macOS Apple Silicon.

- [#1539][usb] — J’ai déplacé la fermeture de la connexion USB du gestionnaire de signaux vers le thread principal de `st-util`. Après une session GDB, la sonde répondait encore à l’issue des **25 cycles sur 25** de la révision testée. [Scripts et journaux][bench]
- [#1540][stdin] — En semihosting, les six essais distants restaient bloqués trois secondes après `SIGINT`, jusqu’à l’arrivée d’un octet. Après correction, **24 essais sur 24** se sont terminés sans saisie, en local et via `st-server` sur le même Mac, sous `SIGINT` et `SIGTERM`. [Relevé des 46 cycles, témoins compris][cycles]

**stable-pretraining · Python, PyTorch, Transformers** — Trois correctifs intégrés du 23 au 28 décembre 2026.

- [#537][vit] — Chargement strict des anciens poids ViT rétabli. Sur RTX 4090, à entrée identique, `last_hidden_state` correspond exactement à la référence Transformers 4.57.6 avec 5.10.4 et 5.27.1, en FP32 et en autocast FP16/BF16. [Neuf tests de compatibilité et huit jobs de CI réussis][ci]. Pour reprendre l’entraînement, l’état de l’ancien optimiseur AdamW demande encore un remappage ou une réinitialisation.
- [#528][logs] — Retours à la ligne et couleurs des tableaux corrigés selon le terminal et `NO_COLOR`. Avec la sortie redirigée, les huit caractères d’échappement et les deux `\n` littéraux du cas de test ont disparu. Six tests ajoutés. Les quatre mêmes échecs persistent dans la suite complète sur macOS.
- [#507][env] — Dans un environnement `uv` sans `pip`, le relevé des dépendances annonçait zéro paquet. J’en ai retrouvé **123** dans le même environnement avec `importlib.metadata`. Aucun paquet n’a été installé pour améliorer les statistiques.

**[MLX #4810][mlx]** — Après [comparaison sur quatre Mac][macs], j’ai documenté les écarts de `random.normal` entre générations de GPU Apple à clé identique. La modification intégrée le 3 novembre 2026 porte sur la documentation.

### Sur le banc des autres

- **[Teensy 4.1 · USB MIDI 2.0][midi]** — Trois fois sur trois, un paquet Flex Data a embarqué le premier mot du `Note On` suivant. J’ai reproduit le défaut sur carte et vérifié la correction proposée côté hôte. [Sketch et outil de test][midibench]
- **[libopencm3 · STM32F070RB][pll]** — Cinq resets par révision pour observer ce que devient la PLL quand le changement d’horloge est demandé mais reste en attente. [Mesures et protocole][pllbench]
- **[Procgen · Apple M3 Pro][procgen]** — Compilation ARM64 et 400 pas de simulation répartis sur trois environnements pour vérifier le correctif d’un autre contributeur.

**[Ma proposition pour kicadiff #33][dru]** reste ouverte au 28 décembre 2026. Une piste de 0,25 mm passait une règle de 0,5 mm parce que le fichier de règles ne faisait pas le voyage. Le correctif conserve le `.kicad_dru` depuis le disque, l’index ou une référence Git. Le défaut distinct des sous-feuilles ERC est signalé dans la même PR.

### À l’atelier et sur scène

Chez [KomplexKapharnaum](https://github.com/KomplexKapharnaum), je suis l’auteur principal de ces deux systèmes.

- **[Batterie Parallelator][bmu]** — Cette carte gère jusqu’à 32 packs de 24 à 30 V. ESP32-S3, mesure INA237 et isolation MOSFET par pack, télémétrie MQTT/InfluxDB, interface LVGL et application iOS. [Banc à six packs][six] · [Hackaday][hack] · [Correctif de CI PlatformIO][pio]
- **[LEDcurtain][led]** — Un nœud Art-Net sur Teensy 4.1 pour piloter 50 bandes LED. [Cartes sous KiCad][pcb]

<details>
<summary>Autres contributions KXKM et outils de l’atelier</summary>

Auteur de [kxkm_Ve.direct](https://github.com/KomplexKapharnaum/kxkm_Ve.direct), contributeur à [STM32_ESP32_firmware](https://github.com/KomplexKapharnaum/STM32_ESP32_firmware), [K32-lib](https://github.com/KomplexKapharnaum/K32-lib), [KXKMSACIO](https://github.com/KomplexKapharnaum/KXKMSACIO) et [KXKM_ESP32_Audio_Battery_hardware](https://github.com/KomplexKapharnaum/KXKM_ESP32_Audio_Battery_hardware).

- **Embarqué** · ESP32 / ESP32-S3, STM32, Teensy 4.1, FreeRTOS, ESP-IDF, PlatformIO
- **Interfaces** · DMX, Art-Net, MIDI, OSC, RS485/Modbus RTU, CAN, I²C, SPI, MQTT, BLE
- **Développement et essais** · KiCad, C/C++, Python, GCC/Clang, GDB, libusb, OpenOCD, intégration continue

</details>

En 2026, j’ai animé **Contrôleur Créatif**, une formation de 35 h autour d’une carte ESP32-S3, de MIDI, d’OSC et d’Art-Net. Avec [Hypneum Lab][lab], je travaille sur la reproductibilité en IA cognitive. Je participe à la relecture pour *ReScience C*, où j’ai également [soumis une réplication préenregistrée][resc].

---

## English

I make noise as **L’Électron Fou**. When people pay me to find out where it’s coming from, I go by **L’Électron Rare**.

I design KiCad boards, write C/C++ firmware and build test benches near Lyon, France. For live performance, I designed the [Battery Parallelator][bmu] for up to 32 packs and the [LEDcurtain Art-Net node][led] for 50 LED strips. I also teach embedded electronics and work on reproducibility at [Hypneum Lab][lab].

### Saïborg, with a diaeresis

My invoices say I’m independent. I depend on a frankly indecent number of people I know only by their handles.

That’s where [Donna Haraway’s cyborg][haraway] comes in for me. I like the feminist irony of *A Cyborg Manifesto*, its impatience with tidy identities and its invitation to build alliances across boundaries. Mine tend to form somewhere between the workshop, the stage and the lab. AI helps me research, write code, review it and document the work. I’m responsible for the questions I ask and the conclusions I publish.

On one [STM32G0316-DISCO][rc], all 67 commands returned zero. The [flash and option bytes][sha] matched the backup after all 11 writes. After a plain erase and write with ST-LINK v1.9.1-rc1, [OpenOCD found the core in HardFault][core] on both runs. With `write --reset`, it was in Thread mode both times. The restore had worked. I’d had the poor taste to ask how the processor was doing, too.

### Merged upstream

- **ST-LINK** — [USB cleanup outside the signal handler][usb] kept the probe responsive over [25 shutdown cycles][bench]. [Interruptible semihosting reads][stdin] let `st-util` exit without input in [24/24 local and remote trials][cycles] on a NUCLEO-F070RB with one Mac hosting both modes.
- **stable-pretraining** — [Legacy ViT weights][vit] load strictly again, with identical hidden states on an RTX 4090 in the tested configurations. Saved AdamW state still needs separate handling. I also fixed [table formatting in redirected logs][logs] and [dependency snapshots without pip][env], recovering 123 packages in the same environment.
- **MLX** — I documented [cross-generation differences in Apple GPU results][mlx] after [testing four Macs][macs].

### Testing and review

I tested other contributors’ work on [Teensy USB MIDI 2.0][midi], [STM32 clock switching][pll] and [Procgen on ARM64][procgen]. My [kicadiff patch for custom DRC rules][dru] is open as of 28 December 2026.

## Contact

[lelectronrare.fr](https://lelectronrare.fr) · [LinkedIn](https://www.linkedin.com/in/electron-rare) · [clement@lelectronrare.fr](mailto:clement@lelectronrare.fr)

*Assisted by a Saïborg. Verified on Earth.*

[haraway]: https://doi.org/10.1017/CBO9780511570940.007
[rc]: https://github.com/electron-rare/hw-test-benches/tree/f3c1fa06c8bda4ce3b47831aa8e1feda3333ca0b/stlink-v1.9.1-rc1-hw-check
[core]: https://github.com/electron-rare/hw-test-benches/blob/f3c1fa06c8bda4ce3b47831aa8e1feda3333ca0b/stlink-v1.9.1-rc1-hw-check/logs/g031-msp-20261227T214715Z/CORE.tsv
[sha]: https://github.com/electron-rare/hw-test-benches/blob/f3c1fa06c8bda4ce3b47831aa8e1feda3333ca0b/stlink-v1.9.1-rc1-hw-check/logs/g031-msp-20261227T214715Z/SHA.tsv
[usb]: https://github.com/stlink-org/stlink/pull/1539
[bench]: https://github.com/electron-rare/hw-test-benches/tree/3f78dbc848a9304edf9d84c8e08a949fa70a3386/nucleo-f070rb-stlink-testing
[stdin]: https://github.com/stlink-org/stlink/pull/1540
[cycles]: https://github.com/electron-rare/hw-test-benches/tree/f77bbcfb59d8d61feb7a19985d7a31b7de48ef1b/nucleo-f070rb-stlink-testing/logs/pr1540-de22c6b
[vit]: https://github.com/galilai-group/stable-pretraining/pull/537
[ci]: https://github.com/galilai-group/stable-pretraining/actions/runs/52256042956
[logs]: https://github.com/galilai-group/stable-pretraining/pull/528
[env]: https://github.com/galilai-group/stable-pretraining/pull/507
[mlx]: https://github.com/ml-explore/mlx/pull/4810
[macs]: https://github.com/ml-explore/mlx/issues/3568#issuecomment-4501536890
[midi]: https://github.com/PaulStoffregen/cores/pull/803#issuecomment-8110740288
[midibench]: https://github.com/electron-rare/hw-test-benches/tree/063b07a3b956e4aaf31dcca0b1720b9b4d39bfe8/teensy41-usb-midi2-pr803
[pll]: https://github.com/libopencm3/libopencm3/pull/1676#issuecomment-8125674442
[pllbench]: https://github.com/electron-rare/hw-test-benches/tree/c6d97786bf46dc91e620d89eda66c406bddd440b/nucleo-f070rb-libopencm3-pll-pr1676
[procgen]: https://github.com/openai/procgen/pull/107#issuecomment-6543235775
[dru]: https://github.com/sksat/kicadiff/pull/33
[bmu]: https://github.com/KomplexKapharnaum/KXKM_Batterie_Parallelator
[six]: https://github.com/KomplexKapharnaum/KXKM_Batterie_Parallelator/pull/13
[hack]: https://hackaday.io/project/207293-kxkm-batterie-parallelator-open-bmu-for-32-parallel-battery-packs
[pio]: https://github.com/KomplexKapharnaum/KXKM_Batterie_Parallelator/pull/14
[led]: https://github.com/KomplexKapharnaum/LEDcurtain
[pcb]: https://github.com/KomplexKapharnaum/LEDcurtain_hardware
[lab]: https://github.com/hypneum-lab
[resc]: https://github.com/ReScience/submissions/issues/147
