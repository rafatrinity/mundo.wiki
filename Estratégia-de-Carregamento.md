**1. Pesquisa de Abordagens (Adaptado para Three.js/Web)**

As técnicas que você listou são fundamentais para gerenciar mundos grandes em jogos. Vamos contextualizá-las para o ambiente web com Three.js:

*   **World Chunking (Divisão em Blocos 3D):**
    *   **Conceito:** O espaço do mundo é dividido em uma grade tridimensional (ou bidimensional para terrenos). Apenas os chunks (pedaços) próximos ao jogador são mantidos na memória e renderizados.
    *   **Implementação com Three.js:** Não há uma função `loadChunk` nativa. Você precisaria criar uma lógica (provavelmente no `WorldManager`) que:
        *   Determine em qual chunk o jogador está.
        *   Identifique os chunks vizinhos necessários (ex: um quadrado de 3x3 ou 5x5 ao redor do chunk atual).
        *   Para cada chunk necessário que *não* esteja carregado:
            *   Solicite seus dados (pode ser um JSON descrevendo os assets e posições, ou um arquivo GLB/GLTF pré-montado para o chunk).
            *   Use o `Resources.lazyLoad` (presente na sua arquitetura) para carregar os assets (modelos 3D, texturas) associados a esse chunk.
            *   Instancie e posicione os objetos na cena principal, possivelmente agrupando-os em um `THREE.Group` por chunk para facilitar o gerenciamento (adição/remoção da cena).
        *   Para chunks carregados que *não* são mais necessários (jogador se afastou):
            *   Remova o `THREE.Group` do chunk da cena principal.
            *   Crucialmente, libere os recursos da GPU: chame `dispose()` nas geometrias, materiais e texturas associadas a esse chunk para evitar vazamentos de memória.
    *   **Exemplos:** Muitos jogos tipo voxel (como Minecraft) usam essa técnica. Existem exemplos no GitHub que demonstram chunking ou conceitos relacionados, como carregamento baseado em proximidade ou origens flutuantes para mundos grandes.

*   **Map Tiling (Adaptação para Terreno 3D):**
    *   **Conceito:** Similar ao chunking, mas frequentemente aplicado a terrenos baseados em heightmaps. O terreno é dividido em tiles (ladrilhos) menores.
    *   **Implementação com Three.js:** Criar múltiplos `THREE.Mesh` com `THREE.PlaneGeometry` para cada tile, deslocando seus vértices com base nos dados do heightmap. Carregar/descarregar tiles de geometria e textura com base na proximidade. Muitas vezes combinado com LOD (Nível de Detalhe) para os tiles de terreno (tiles distantes usam geometrias menos detalhadas).

*   **Asset Streaming (Carregamento Dinâmico de Assets):**
    *   **Conceito:** Carregar e descarregar assets individuais (modelos, texturas) sob demanda, baseado na proximidade ou visibilidade, não necessariamente atrelado a um chunk fixo.
    *   **Implementação com Three.js:** É mais um *componente* de outras estratégias (como chunking) do que uma estratégia de *estruturação do mundo* por si só. Dentro de um chunk que você decide carregar, você *transmite* (stream) os assets necessários usando `Resources.lazyLoad`. A lógica de decidir *quais* assets carregar/descarregar fica mais complexa se não estiver vinculada a chunks. Requer um sistema eficiente para determinar a relevância de cada asset e gerenciar seu ciclo de vida (load/unload/dispose).

*   **Procedural Content Generation (PCG):**
    *   **Conceito:** Gerar conteúdo do mundo (terreno, vegetação, estruturas) algoritmicamente em vez de armazenar tudo pré-definido.
    *   **Implementação com Three.js:**
        *   **Geração de Terreno:** Usar algoritmos de ruído (Perlin, Simplex) para criar heightmaps ou vértices de `THREE.BufferGeometry`. Pode ser feito no cliente (possivelmente em Web Workers para não travar a thread principal) ou no servidor (gerar dados do chunk e enviar ao cliente). Bibliotecas como `three.terrain.js` existem, mas verifique a compatibilidade com versões recentes do Three.js.
        *   **Geração de Detalhes:** Após carregar um chunk (definido manualmente ou proceduralmente), usar PCG para popular com detalhes (árvores, rochas, etc.). Isso pode reduzir a quantidade de dados que precisam ser armazenados/transmitidos para cada chunk.
        *   **Shaders:** Pode-se usar shaders para gerar texturas ou até detalhes geométricos proceduralmente na GPU.
    *   **Bibliotecas/Padrões:** O core do Three.js fornece as ferramentas para criar geometrias e materiais. A lógica de PCG em si geralmente vem de algoritmos matemáticos implementados em JavaScript ou GLSL (shaders).

*   **Considerações Adicionais para Three.js/Web:**
    *   **LOD (Level of Detail):** Essencial. Reduzir a complexidade de modelos distantes. Issue #15 já planeja para avatares, mas deve ser aplicado a objetos do mundo também. Three.js tem `THREE.LOD` para ajudar.
    *   **Instancing:** Para renderizar muitos objetos idênticos (árvores, pedras), usar `THREE.InstancedMesh` é muito mais performático que meshes individuais.
    *   **Frustum Culling:** Three.js faz isso automaticamente (não renderiza objetos fora do campo de visão da câmera), mas funciona melhor com objetos/chunks bem definidos.
    *   **Occlusion Culling:** Mais complexo (não renderizar objetos escondidos por outros). Não é nativo do Three.js e geralmente requer bibliotecas ou implementações customizadas (ex: usando raycasting ou depth buffer).
    *   **Web Workers:** Para tarefas pesadas que não precisam de acesso direto à cena (como geração procedural de dados de chunk, física complexa), usar Web Workers evita bloquear a thread principal.
    *   **Formato de Assets:** GLTF/GLB é o padrão recomendado para Three.js, otimizado para web. Use compressão (Draco, Meshopt).

**2. Avaliação de Trade-offs (Contextualizada para "Mundo")**

Vamos criar uma tabela comparativa focada nos aspectos relevantes para seu projeto (mundo aberto, web, multiplayer, performance):

| Técnica/Abordagem         | Performance Renderização (GPU) | Performance CPU (Lógica) | Uso de Memória | Carregamento Percebido | Complexidade Implementação (Three.js/JS) | Escalabilidade | Flexibilidade Edição | Requisitos Rede/Armazenamento | Ideal para "Mundo"? |
| :------------------------ | :----------------------------- | :----------------------- | :------------- | :--------------------- | :--------------------------------------- | :------------- | :--------------------- | :---------------------------- | :------------------ |
| **Chunking + Streaming**  | +++ (Frustum Culling eficaz)   | ++ (Lógica clara: carregar/descarregar vizinhos) | ++ (Controlado por nº chunks ativos) | +/- (Picos ao cruzar bordas de chunk, mitigados por pré-carregamento) | Moderada a Alta (Requer `WorldManager` robusto, gestão `dispose()`) | +++ (Adicionar chunks é direto) | ++ (Editar chunks individuais é viável com ferramentas) | ++ (Dados de chunk + Assets por chunk) | **Muito Promissora** |
| **Tiling (Terreno) + Streaming** | +++ (Similar ao Chunking)      | ++ (Similar ao Chunking) | ++ (Controlado) | +/- (Similar ao Chunking) | Moderada (Focado em terreno)           | ++ (Escala bem para terrenos) | ++ (Ferramentas de edição de heightmap) | ++ (Tiles de heightmap/textura) | **Boa para Terreno** (Pode complementar Chunking) |
| **Asset Streaming Puro**    | + (Culling menos eficiente que chunks) | -- (Lógica complexa de visibilidade/proximidade por asset) | -- (Difícil prever/controlar pico de memória) | ++ (Potencialmente mais suave, sem "paredes" de chunk) | Muito Alta (Gerenciar ciclo de vida de cada asset individualmente) | + (Difícil otimizar em escala muito grande) | +++ (Muito flexível a nível de asset) | + (Transferência granular de assets) | **Menos Ideal como base** (Melhor como *parte* do chunking) |
| **PCG (Cliente, Real-time)** | +/- (Custo de geração na GPU/CPU pode impactar) | --- (Muito pesado para o cliente, risco de travamentos) | +/- (Memória para dados gerados) | +++ (Mundo "infinito" sem loading aparente) | Muito Alta (Algoritmos complexos, otimização em workers) | +++ (Teoricamente infinito) | --- (Difícil/Impossível editar manualmente) | + (Apenas algoritmos/seeds) | **Arriscado para Web (Performance)** |
| **PCG (Servidor -> Cliente)** | ++ (Similar ao Chunking)      | +++ (Servidor faz trabalho pesado) | ++ (Similar ao Chunking) | +/- (Latência: gerar chunk no server + transferir) | Muito Alta (Lógica complexa cliente-servidor para PCG) | +++ (Escalabilidade do servidor é o limite) | --- (Difícil editar manualmente) | ++ (Dados do chunk gerado) | **Viável, mas complexo** (Alternativa ao design manual) |
| **Híbrido (Chunking + Streaming + LOD + talvez PCG para detalhes)** | +++ | ++ | ++ | ++ (Combina estrutura com carregamento suave e otimizações) | Alta (Combina complexidades, mas modularizável) | +++ | ++ | ++ | **Ideal** |

**Análise dos Trade-offs para "Mundo":**

*   **Performance:** Chunking oferece a melhor estrutura para culling e gerenciamento de memória/GPU. LOD é crucial. Streaming dentro dos chunks é necessário para carregar os assets.
*   **Complexidade:** Chunking + Streaming é complexo, mas gerenciável com boa arquitetura (`WorldManager`, `Resources`). PCG adiciona outra camada de complexidade.
*   **Escalabilidade:** Chunking e PCG são inerentemente escaláveis.
*   **Flexibilidade:** Mundos baseados em chunks/assets pré-definidos são mais fáceis de editar por artistas/designers do que mundos puramente procedurais.
*   **Rede/Armazenamento:** Chunking requer o envio dos dados/assets de cada chunk. PCG no cliente minimiza isso, mas sobrecarrega o cliente. PCG no servidor é um meio-termo. Streaming de assets individuais pode ser mais granular, mas talvez menos eficiente em termos de requisições HTTP se não for bem gerenciado.
*   **Multiplayer:** Chunking ajuda o servidor a saber quais informações são relevantes para cada jogador (network culling).

**3. Seleção da Estratégia**

Com base na análise, a **abordagem híbrida** é a mais recomendada para o projeto "Mundo":

*   **Base:** **World Chunking (Divisão em Blocos 3D)**. O `WorldManager` será responsável por identificar os chunks ativos em torno do jogador local.
*   **Carregamento:** **Asset Streaming sob demanda por Chunk**. Quando um chunk se torna ativo, o `WorldManager` requisita seus dados (ex: um JSON) e usa o `Resources.lazyLoad` para carregar assincronamente os assets (modelos GLTF/GLB, texturas) referenciados nesse JSON.
*   **Otimização:**
    *   **LOD (Level of Detail):** Implementar `THREE.LOD` para os assets dentro dos chunks (complementando a Issue #15). Assets mais distantes usam modelos/texturas mais simples.
    *   **Instancing:** Usar `THREE.InstancedMesh` para objetos repetidos (vegetação, etc.) dentro dos chunks.
    *   **Gestão de Memória:** Implementar rigorosamente a liberação de recursos (`dispose()`) quando um chunk é descarregado.
*   **Possível Adição Futura:** **PCG para Detalhes**. Poderia ser usado para popular os chunks com elementos secundários (grama, pequenas rochas, etc.) após o carregamento da estrutura principal, reduzindo a quantidade de dados a serem definidos manualmente por chunk. A geração do terreno em si também pode ser procedural, se desejado.

**Justificativa:** Esta abordagem oferece o melhor equilíbrio:
*   **Estrutura e Performance:** O chunking organiza o mundo, facilitando o culling e o gerenciamento de memória/carga.
*   **Carregamento Eficiente:** O streaming sob demanda evita carregar o mundo inteiro de uma vez, crucial para a web.
*   **Otimização:** Permite aplicar técnicas como LOD e Instancing de forma eficaz dentro de cada chunk.
*   **Escalabilidade:** O sistema pode ser expandido adicionando mais chunks.
*   **Desenvolvimento:** Permite trabalho paralelo (design de chunks, implementação do `WorldManager`, otimização de assets).
*   **Alinhamento:** Encaixa-se perfeitamente na arquitetura proposta com `WorldManager` e `Resources.lazyLoad`.

**Exemplo da Estratégia Escolhida:** "Adotaremos uma estratégia de **Chunks 3D** com **streaming de assets (GLTF/GLB) sob demanda**. O `WorldManager` carregará um grid de chunks (ex: 5x5) ao redor do jogador local, utilizando `Resources.lazyLoad` para buscar os assets definidos em um arquivo JSON por chunk. Chunks fora do alcance serão descarregados, com seus recursos liberados via `dispose()`. LOD será aplicado aos assets."

**4. Documentação Técnica (Esboço para Issue #16)**

O documento (ex: `docs/world-loading.md` ou na descrição da Issue #16) deve conter:

*   **Estratégia Selecionada:** Descrição detalhada da abordagem híbrida (Chunking 3D + Asset Streaming por Chunk + LOD).
*   **Justificativa:** Resumo dos trade-offs avaliados e por que essa abordagem é a melhor para os requisitos do projeto "Mundo" (performance web, mundo aberto, multiplayer, flexibilidade).
*   **Requisitos de Implementação:**
    *   **Definição do Chunk:**
        *   **Grid:** Como o mundo é dividido (tamanho do chunk em unidades do mundo, sistema de coordenadas dos chunks).
        *   **Formato de Dados:** Um arquivo por chunk (ex: `/world/chunks/x1_y0_z2.json`). O JSON conterá uma lista de assets a serem carregados, com seus respectivos paths (ex: `assets/models/tree_pine.glb`), posições, rotações e escalas *relativas ao canto do chunk*. Pode incluir também dados de terreno (se não for um asset separado) ou referências a outros chunks/prefabs.
    *   **Lógica de Carregamento/Descarregamento:**
        *   **Gatilho:** Posição do jogador local. O `WorldManager` monitora a posição e recalcula o conjunto de chunks ativos quando o jogador cruza uma borda de chunk.
        *   **Range:** Definir o número de chunks vizinhos a manter carregados (ex: 1 chunk de distância em cada eixo - totalizando 3x3x3 = 27 chunks, ou 3x3 = 9 se for 2D para terreno). Considerar um range maior para pré-carregamento.
        *   **Gerenciamento de Estado:** O `WorldManager` mantém o estado de cada chunk (não carregado, carregando, carregado, descarregando).
        *   **Pool de Chunks?:** Considerar reutilizar objetos `THREE.Group` para chunks para otimizar alocação/desalocação.
    *   **Integração com `Resources`:** O `WorldManager`, ao decidir carregar um chunk, usa `Resources.lazyLoad(assetPath)` para cada asset listado no JSON do chunk. Usa `Promise.all()` ou similar para saber quando todos os assets de um chunk estão prontos.
    *   **Gerenciamento no `World`:** O `WorldManager` adiciona/remove os `THREE.Group` dos chunks carregados/descarregados da cena principal gerenciada pelo `World`.
    *   **Considerações Multiplayer:**
        *   **Relevância (Network Culling):** O servidor *precisa* saber em qual chunk (ou área geral) cada jogador está para enviar apenas as atualizações de entidades relevantes (outros jogadores, objetos interativos) que estão nos chunks próximos. Isso evita sobrecarga de rede.
        *   **Carregamento de Mundo:** O *cliente* é responsável por carregar a geometria/assets do mundo com base na sua própria posição. O servidor geralmente não envia os dados do mundo estático (a menos que seja PCG no servidor), apenas o estado das entidades dinâmicas.
        *   **Sincronização de Chunks (Opcional):** Se chunks puderem ser modificados dinamicamente (ex: construção/destruição estilo Minecraft), o estado do chunk precisa ser sincronizado pelo servidor. Para um mundo maioritariamente estático, isso não é necessário.

Este plano detalhado deve fornecer uma base sólida para iniciar a implementação da Issue #16, garantindo que o mundo do seu projeto possa crescer de forma otimizada e performática no ambiente web.