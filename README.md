# YouRelax — Estúdio Criativo & Sons Ambientes

## Autoria e contexto

**Autoria e desenvolvimento:** Gabriella Piovani dos Santos.  
**Disciplina:** Literatura e Novas Mídias.  
**Professora:** Rejane Rocha.  
**Colaboração/orientação mencionada na obra:** André Pithon Calio, Dayane Argentino e Gabriel Henrique Gomes.

Essas identificações seguem os créditos apresentados na versão HTML recebida. A obra a apresenta como um trabalho autoral desenvolvido para a disciplina.

## Apresentação

YouRelax é uma releitura artística da plataforma YouTube. A proposta reúne vídeos relaxantes, conteúdos humorísticos e recursos de ambientação, ao mesmo tempo que representa criticamente o incômodo causado pelo excesso de anúncios e por mecanismos de monetização e estímulo ao consumo presentes em plataformas digitais.

A interface simula elementos familiares de uma plataforma de vídeos e incorpora um estúdio interativo, ferramentas de foco e recursos visuais/sonoros. A experiência combina acolhimento e humor com uma crítica à publicidade invasiva.

## Ferramentas e tecnologias

- **HTML5:** estrutura e organização das telas.
- **CSS:** apresentação visual e estilos personalizados.
- **JavaScript:** navegação entre telas, catálogo de sessões, controles interativos, temporizador, visualizador em canvas e armazenamento de preferências locais.
- **Tailwind CSS via CDN:** classes utilitárias de estilo.
- **Google Fonts:** famílias tipográficas carregadas externamente.
- **Font Awesome via CDN:** ícones da interface.
- **YouTube incorporado (iframe):** permite carregar conteúdo do YouTube quando a pessoa usuária cola um link compatível.
- **ChatGPT (OpenAI):** apoio, nesta etapa de preparação da entrega, à revisão técnica do HTML, ajuste de caminhos relativos dos vídeos, elaboração da documentação e organização do pacote. Não há informação confirmada no material fornecido sobre outras ferramentas de IA utilizadas durante a concepção original.

Não é necessário instalar pacotes com npm para executar a versão estática entregue.

## Organização dos arquivos

```text
YouRelax_Entrega_GitHub/
├── index.html
├── README.md
├── LICENSE.txt
└── videos/
    ├── dublagem brasileira.mp4
    ├── filhote_dachshund_fofo.mp4
    ├── gatinhos doidos.mp4
    ├── relaxante.mp4
    ├── rotinadeumagarota.mp4
    ├── respira.mp4
    ├── Estudo em Hogwarts.mp4
    ├── Estudo fofocozy.mp4
    └── pai da Coraline.mp4
```

As capas vetoriais personalizadas usadas pela interface estão incorporadas no próprio `index.html`. Os nove vídeos locais ficam na pasta `videos/`; os caminhos do código foram ajustados para essa estrutura.

## Como executar localmente

1. Baixe e extraia o arquivo ZIP.
2. Abra a pasta `YouRelax_Entrega_GitHub`.
3. Abra `index.html` em um navegador atualizado, como Google Chrome, Firefox ou Microsoft Edge.
4. Navegue pelas seções e selecione os vídeos para testar a reprodução.

Se o navegador restringir a reprodução ou o acesso a arquivos locais, execute um servidor HTTP simples a partir da pasta do projeto:

```bash
python -m http.server 8000
```

Depois, acesse `http://localhost:8000` no navegador. Esse comando requer Python instalado; não instala dependências do projeto.

## Publicação no GitHub Pages

A obra é uma página estática e **é compatível, em princípio, com GitHub Pages**:

1. Crie um repositório no GitHub.
2. Envie `index.html`, `README.md`, `LICENSE.txt` e a pasta `videos/`, preservando os nomes e a estrutura.
3. Nas configurações do repositório, abra **Pages**.
4. Selecione a publicação a partir da branch principal (`main`) e da pasta raiz (`/`).
5. Salve e aguarde a publicação. O endereço será exibido pelo GitHub Pages nas configurações.

Os vídeos aumentam o tamanho do repositório e podem afetar o tempo de carregamento. Antes da publicação, confira os limites atuais do GitHub para tamanho de arquivos e repositórios.

## Dependências externas e limitações

A página carrega recursos de terceiros pela internet:

- Tailwind CSS: `https://cdn.tailwindcss.com`
- Google Fonts: `https://fonts.googleapis.com`
- Font Awesome: `https://cdnjs.cloudflare.com`
- Selos gráficos da Creative Commons: `https://mirrors.creativecommons.org`
- Conteúdo de vídeo incorporado: YouTube.

Sem conexão com a internet, os arquivos locais de vídeo continuam presentes, mas fontes, ícones, estilos do CDN, imagens do selo CC e conteúdo incorporado do YouTube podem não carregar. O projeto não inclui cópias locais dessas bibliotecas externas.

A reprodução automática pode ser bloqueada pelo navegador. Alguns recursos de armazenamento de preferências usam `localStorage`; o comportamento pode variar conforme as configurações de privacidade do navegador. A experiência visual em diferentes tamanhos de tela e a publicação efetiva no GitHub Pages ainda precisam de teste no ambiente de destino.

Alguns nomes de capas raster referenciados como melhoria visual no código original não acompanham os arquivos enviados. A interface também possui capas SVG personalizadas incorporadas e tratamento de erro para as imagens opcionais; por isso, a ausência dessas capas não impede a estrutura principal da página de ser carregada.

## Créditos e materiais de terceiros

Os créditos abaixo foram transcritos ou resumidos das informações de direitos autorais presentes no próprio código da obra:

- **Melhores Cenas da Dublagem Brasileira:** trechos de *Tá Dando Onda*, *A Nova Onda do Imperador*, *Hércules*, *Vida de Inseto* e *Mulan*, com edição atribuída no código a Gabrielaw_; direitos pertencentes aos respectivos estúdios.
- **Filhote de cachorro:** clipe de dachshund; direitos do criador/canal original.
- **Gatinhos doidos:** compilado; direitos dos respectivos criadores e tutores.
- **Momentos Satisfatórios & Relaxantes:** compilado; direitos dos criadores originais.
- **Girl in Her Room — The Night Routine:** animação; direitos da criadora original.
- **Meditopia — Respiração Guiada:** vídeo de respiração 4-7-8; crédito © Meditopia.
- **Estudo em Hogwarts** e **Estudo Cozy:** vídeos de ambiente de estudos; direitos dos respectivos criadores.
- **Pai da Coraline:** trecho audiovisual; direitos dos respectivos titulares.

Os materiais audiovisuais de terceiros não passam a ser licenciados pela licença Creative Commons desta obra. A licença indicada abaixo se aplica somente aos elementos originais que a autora tem direito de licenciar. Antes da publicação pública, a equipe deve conferir as permissões, atribuições e condições de uso de cada vídeo e de cada trecho de obra audiovisual.

A autora também forneceu os seguintes links do YouTube como referências de materiais audiovisuais. Como não foi fornecido um mapeamento individual entre cada link e cada arquivo MP4, eles são listados sem atribuição específica:

1. https://youtu.be/hvi3J3yBRXI
2. https://youtu.be/LtTSELHS1b8
3. https://youtu.be/Bru3aJoXV64
4. https://youtu.be/rXHQ7Lw4pQE
5. https://youtu.be/AX1Qz1ToTYU
6. https://youtu.be/2w-FNiySmKk
7. https://youtu.be/wra4tQS3fXk
8. https://youtu.be/eW26JA0U0uM
9. https://youtu.be/oGtH8v0qVBc

## Licença

**Creative Commons Atribuição-NãoComercial-CompartilhaIgual 4.0 Internacional — CC BY-NC-SA 4.0**

- Identificação: CC BY-NC-SA 4.0.
- Texto explicativo em português: https://creativecommons.org/licenses/by-nc-sa/4.0/deed.pt_BR
- Texto legal: https://creativecommons.org/licenses/by-nc-sa/4.0/legalcode

A licença exige atribuição, proíbe uso comercial e determina que adaptações sejam compartilhadas sob a mesma licença. Ela não substitui nem altera os direitos de terceiros sobre vídeos, músicas, imagens ou trechos incorporados.

## Endereço público

**Não informado até o momento.** Após a publicação no GitHub Pages, acrescente aqui o endereço público fornecido pelo GitHub.

## Verificações realizadas e testes pendentes

### Verificado durante a preparação deste pacote

- O HTML de origem mais recente foi utilizado como base.
- Os nove arquivos MP4 enviados nesta conversa foram incluídos.
- Os nomes e caminhos locais dos vídeos foram ajustados para a pasta `videos/`.
- A identificação da licença CC BY-NC-SA 4.0 foi incluída na página e documentada aqui.
- A sintaxe dos blocos JavaScript foi verificada com `node --check`.
- A estrutura do ZIP e a presença dos arquivos foram conferidas.

### Ainda precisa ser testado pela equipe/autora

- Abrir a página em navegadores e dispositivos diferentes.
- Clicar em cada sessão e confirmar a reprodução dos nove vídeos.
- Conferir os recursos interativos, temporizador, controles de som e persistência de preferências.
- Verificar a aparência e o funcionamento com e sem conexão à internet.
- Publicar em um repositório de teste e validar a execução no GitHub Pages.
- Confirmar as atribuições e permissões de todos os materiais de terceiros.

Este README registra as verificações feitas na preparação do pacote; não afirma que os testes pendentes já foram realizados.
