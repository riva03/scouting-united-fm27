# Scouting United 0.12.0 for Football Manager 27

[English](#english) · [Español](#español) · [Português](#português)

[Download the Windows ZIP](../../releases/download/v0.12.0/scouting-united-fm27-0.12.0-windows.zip) · [Release notes and checksum](../../releases/tag/v0.12.0)

![Illustrative scouting report and radar](scouting-united-cover.png)

## English

Scouting United adds a scouting and performance analysis panel inside FM27. Search by role, choose leagues and competition tiers, and filter by specific stat percentiles or by players your club has scouted. Open a player report to see the chosen reference group and sample. Pin two players to compare their stats on a radar and in a detailed table.

**This preview requires Football Manager 27 patch 27.1.1 on Steam for Windows x64. On 27.2.0 and other patches the panel stays disabled.** The loader tested was BepInEx 6.0.0-be.793 (Unity IL2CPP, Windows x64).

1. If needed, install [BepInEx 6.0.0-be.793 for Windows x64](https://builds.bepinex.dev/projects/bepinex_be/793/BepInEx-Unity.IL2CPP-win-x64-6.0.0-be.793%2Bdbc82f0.zip) using the [official IL2CPP installation guide](https://docs.bepinex.dev/master/articles/user_guide/installation/unity_il2cpp.html). Launch FM once and close it.
2. Extract the ZIP and merge its **BepInEx** folder into the game installation directory next to **fm.exe**. In Steam, use **Manage → Browse local files** to find it.
3. Launch the game, load a save and choose **Scouting** below the top bar. Language follows the game by default and can be changed in the panel.
4. To uninstall, close FM27 and remove **BepInEx/plugins/ScoutingUnited/**. Keep your loader if other plugins use it.

The club's staff and native analysis level affect the depth of reports. Observed duo and trio analysis requires your club to reach performance analysis level 3 and a compatible match-event capture. Recruitment fit estimates profile complementarity from league data and scouting reports. [Optional match capture and calculation methods](docs/Analitica-de-unidades.md).

## Español

Scouting United añade un panel de ojeo y rendimiento dentro de FM27. Busca por rol, elige ligas y tiers, y filtra por percentiles de estadísticas concretas o por jugadores que tu club ha ojeado. La ficha individual muestra el grupo de referencia y el tamaño de muestra. Fija dos jugadores para comparar sus estadísticas en radar y tabla.

**Esta versión preliminar requiere Football Manager 27 27.1.1 en Steam para Windows x64. En 27.2.0 y otros parches, el panel permanece desactivado.** La prueba se hizo con BepInEx 6.0.0-be.793 (Unity IL2CPP para Windows x64).

1. Si hace falta, instala [BepInEx 6.0.0-be.793 para Windows x64](https://builds.bepinex.dev/projects/bepinex_be/793/BepInEx-Unity.IL2CPP-win-x64-6.0.0-be.793%2Bdbc82f0.zip) siguiendo su [guía oficial para IL2CPP](https://docs.bepinex.dev/master/articles/user_guide/installation/unity_il2cpp.html). Abre FM una vez y ciérralo.
2. Descomprime el ZIP y combina su carpeta **BepInEx** con la de la instalación, junto a **fm.exe**. Desde Steam usa **Administrar → Ver archivos locales**.
3. Carga una partida y abre **Scouting** debajo de la barra superior. El idioma sigue el del juego y también puedes cambiarlo en el panel.
4. Para desinstalarlo, cierra FM27 y elimina **BepInEx/plugins/ScoutingUnited/**. Conserva el cargador si otros plugins lo necesitan.

El cuerpo técnico y el nivel de análisis del club afectan el detalle de los informes. El análisis observado de parejas y tríos requiere nivel 3 de análisis de rendimiento y una captura compatible de eventos del partido. El encaje de fichajes estima la complementariedad usando datos de liga e informes de ojeo. [Captura opcional y métodos de cálculo](docs/Analitica-de-unidades.md).

## Português

O Scouting United acrescenta um painel de observação e desempenho ao FM27. Pesquisa por função, seleciona ligas e escalões e filtra por percentis de estatísticas específicas ou pelos jogadores observados pelo teu clube. O relatório individual mostra o grupo de referência e o tamanho da amostra. Fixa dois jogadores para os comparar num radar e numa tabela detalhada.

**Esta versão preliminar requer o Football Manager 27 27.1.1 na Steam para Windows x64. Na versão 27.2.0 e nas outras versões, o painel fica desativado.** O teste foi efetuado com o BepInEx 6.0.0-be.793 (Unity IL2CPP para Windows x64).

1. Se necessário, instala o [BepInEx 6.0.0-be.793 para Windows x64](https://builds.bepinex.dev/projects/bepinex_be/793/BepInEx-Unity.IL2CPP-win-x64-6.0.0-be.793%2Bdbc82f0.zip) seguindo o [guia oficial para IL2CPP](https://docs.bepinex.dev/master/articles/user_guide/installation/unity_il2cpp.html). Abre o FM uma vez e fecha-o.
2. Extrai o ZIP e junta a pasta **BepInEx** à pasta da instalação, ao lado de **fm.exe**. Na Steam, escolhe **Gerir → Explorar ficheiros locais**.
3. Carrega uma carreira e seleciona **Scouting** por baixo da barra superior. O idioma acompanha o do jogo e também pode ser alterado no painel.
4. Para desinstalar, fecha o FM27 e remove **BepInEx/plugins/ScoutingUnited/**. Mantém o carregador se outros plugins o utilizarem.

A equipa técnica e o nível de análise do clube afetam o detalhe dos relatórios. O módulo de duplas e trios exige o nível 3 de análise de desempenho e uma captura compatível de eventos do jogo. A análise de contratações estima a complementaridade com base nas estatísticas de liga e nos relatórios de observação. [Captura opcional e método](docs/Analitica-de-unidades.md).

## Credits / Créditos

Interoperability adapters from [FootballManagerMCP](https://github.com/FootballManagerMCP/FootballManagerMCP/tree/f40520b4a6054013f93cc0699fe5edff87d679e4). [MIT notice](licenses/FootballManagerMCP-MIT.txt).

Optional recording and parsing with [FMMatchLens 0.9.0](https://github.com/osnsyc/FMMatchLens/releases/tag/v0.9.0).

AI assistance was used in developing and documenting the plugin. Football Manager is a trademark of its respective owners. Scouting United is an independent community mod.
