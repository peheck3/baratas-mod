# Baratas (Fabric 1.20.1)

Mod de baratas gigantes: spawnam em bandos de 3 a 6 em todo o Overworld,
sobem paredes, atacam em grupo e dropam Carapaça de Barata.

## Como gerar o .jar
**Opção fácil (sem instalar nada):**
1. Crie um repositório no GitHub e envie todos estes arquivos.
2. Aba *Actions* -> workflow "build" -> baixe o artefato `baratas-mod`.

**No PC:** instale Java 17 + Gradle 8.5 e rode `gradle build`.
O jar fica em `build/libs/baratas-1.0.0.jar`.

Coloque o jar + Fabric API (Modrinth) na pasta mods.
