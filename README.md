<div align="center">

# Ophiuchus

<img src="docs/showcase/ophiuchus-2-15.png" alt="Ophiuchus com a marca atual e o console no modo Engenharia" width="1100" />

**Estúdio de engenharia de software com agentes de IA e execução supervisionada.**

![Versão 2.15.1](https://img.shields.io/badge/versão-2.15.1-7054ba)
![Web local](https://img.shields.io/badge/web-local-365db0)
![Desktop Windows beta](https://img.shields.io/badge/Windows-desktop%20beta-403352)

[Instalação](#instalação) · [Configurar IA](#configurar-ia) · [Trabalhar em um projeto](#trabalhar-em-um-projeto) · [Chat e imagens](#chat-e-imagens) · [Desktop](#desktop-windows-beta) · [Changelog](CHANGELOG.md)

</div>

Abra uma pasta, descreva uma mudança e acompanhe o trabalho desde o pedido até o diff. O Ophiuchus pode responder no chat, analisar um projeto, preparar uma edição pontual ou coordenar seis agentes para especificar, implementar, revisar, validar e documentar uma entrega. Você escolhe os modelos e autoriza o envio de contexto, os testes e a gravação no projeto em etapas separadas.

## O fluxo em ação

![Demonstração animada da equipe de agentes, da autorização do pedido até a aplicação e reversão de um arquivo](docs/showcase/equipe.gif)

*Prévia offline gravada na interface do Ophiuchus. O cenário demonstra o fluxo com dados simulados e sem chamadas a modelos.*

## Instalação

Use Node.js 20.19+ ou 22.12+. O Docker é necessário para executar os testes isolados dos projetos.

```bash
git clone https://github.com/lukinha21/ophiuchus-agentic-console.git
cd ophiuchus-agentic-console
npm ci
```

Inicie a API em um terminal e mantenha-o aberto:

```bash
npm run api
```

Em outro terminal:

```bash
npm run dev -- --host 127.0.0.1
```

Abra o endereço indicado pelo Vite, normalmente `http://127.0.0.1:5173`. A API local escuta em `127.0.0.1:4317`.

<details>
<summary>Ver o Console após iniciar</summary>

![Console inicial do Ophiuchus com API local conectada](docs/screenshots/v215-console.png)

</details>

### Experimentar sem uma chave de API

```bash
npm run preview:studio
```

Abra `http://127.0.0.1:5195/preview.html`, clique em **Abrir pasta**, escolha **Equipe completa**, marque a autorização demonstrativa de envio e envie um pedido. Acrescente `?state=review`, `?state=ready`, `?state=blocked` ou `?state=failed` à URL para ver uma etapa em revisão, uma proposta pronta, um bloqueio ou uma falha recuperável. A prévia usa a interface do projeto com dados simulados, conforme indica a faixa no topo.

## Configurar IA

### 1. Conectar um provedor

1. Abra a engrenagem na barra lateral e selecione **Provedores**.
2. Escolha OpenAI, Google Gemini, Anthropic, OpenRouter, **Custom / OpenAI-compatible** ou **Mock offline**.
3. Para usar chave de API, crie ou desbloqueie o cofre local com sua senha mestra. A criação requer pelo menos 12 caracteres. Selecione **API Key**, informe a chave e clique em **Salvar chave com segurança**. No provedor personalizado, configure também o endpoint e os modelos.
4. Use **Consultar modelos disponíveis** para carregar o catálogo quando o provedor oferecer essa opção. Os fluxos de entrada com conta dependem do provedor e da configuração OAuth. O **Mock offline** permite explorar o fluxo do aplicativo sem chave.

### 2. Vincular os modelos aos agentes

Abra **Agentes e modelos**. Selecione o provedor e o modelo de cada papel. O vínculo é salvo localmente ao alterar a seleção. Você pode usar um único modelo em toda a equipe ou combinar provedores. Para uma primeira execução offline no app, vincule os seis agentes ao **Mock offline**. Configure também o gerador de imagens se pretende usar esse fluxo.

![Demonstração animada da configuração de provedores e da seleção do modelo do Desenvolvedor](docs/showcase/modelos.gif)

*Aplicativo com API local. A demonstração usa o Mock offline.*

<details>
<summary>Ver o cofre e a tela de modelos</summary>

![Configuração de provedores, cofre local e consulta ao catálogo](docs/screenshots/v215-provedores.png)

![Central de configuração com seletores de provedor e modelo por agente](docs/screenshots/v215-modelos.png)

</details>

| Agente | Responsabilidade |
| --- | --- |
| Orquestrador | Decompõe o pedido em plano e critérios de aceite. |
| Arquiteto | Define a especificação e os contratos técnicos. |
| Desenvolvedor | Monta a proposta de implementação em uma cópia isolada. |
| Revisor | Confere a proposta e sinaliza problemas para correção. |
| QA | Revisa os critérios e distingue verificações estáticas de evidências de testes. |
| Documentação | Registra as mudanças e consolida a entrega. |

### 3. Ajustar a execução

Na aba **Preferências** da central de configuração, ajuste os limites de saída, o contexto recente e o nível de autonomia. A sequência avança com os modelos vinculados aos agentes e pausa nos checkpoints definidos pelo nível de autonomia. Os modelos e as opções da execução são registrados quando ela começa. Em falhas recuperáveis, você pode trocar o modelo da etapa interrompida durante a retomada.

![Aba Preferências com controles de execução e contexto](docs/screenshots/v215-execucao.png)

## Trabalhar em um projeto

1. Clique em **Abrir pasta** e selecione uma cópia do seu projeto. O exemplo [Project Lab](examples/project-lab) tem um erro proposital e testes existentes.
2. Navegue pelo explorador, selecione arquivos relevantes ou use o contexto automático. Em **Contexto e permissões**, escolha o modo e autorize o envio do pedido e dos arquivos de contexto aos modelos.
3. Envie um objetivo verificável. Exemplo: “Corrija o erro na função do Project Lab sem alterar a API pública e confira o resultado com os testes existentes.”
4. Acompanhe as etapas no chat. Use **Arquivos** para abrir a proposta, **Histórico** para consultar execuções e **Testes** para verificar a validação.
5. Revise o diff, autorize os testes na cópia isolada se aplicável e aprove os arquivos que deseja gravar. O botão **Desfazer** reverte um arquivo aplicado quando a verificação de conflitos permitir.

| Modo | Quando usar |
| --- | --- |
| **Automático** | Para escolher o caminho pelo tamanho e pela intenção do pedido. Uma mudança pontual pode passar por Desenvolvedor, Revisor e QA. Mudanças em vários arquivos ou caminhos sensíveis podem ampliar o fluxo. |
| **Equipe completa · 6 agentes** | Para planejar e executar uma mudança com as seis etapas. |
| **Analisar** | Para investigar e responder sobre o projeto com o contexto autorizado. |
| **Edição direta** | Para preparar uma proposta pontual com o modelo do Desenvolvedor, mantendo a aprovação por arquivo. |

![Fluxo da equipe de agentes no Console, em prévia com dados simulados](docs/screenshots/v215-pipeline.png)

### Inspecionar etapas e retomar falhas

Abra **Preferências visuais → Engenharia** e selecione uma etapa no fluxo. O Inspector traz **Resumo**, **Eventos** e **Entrada/saída**, incluindo detalhes da tentativa e do modelo conforme disponíveis. Se a falha permitir retomada, escolha um prazo de **90 ou 180 segundos** e, se necessário, outro modelo para a etapa. O fluxo preserva as etapas concluídas e registra a troca.

Os repasses entre agentes seguem contratos estruturados e validados localmente. Você pode usar a seleção automática por capacidade do modelo ou o modo de compatibilidade máxima. O cache explícito é opcional e depende do provedor. [Contratos entre provedores](MULTIPROVIDER_CONTRACTS.md).

![Demonstração animada de falha por prazo, troca de modelo e retomada da etapa](docs/showcase/retomada.gif)

*Prévia offline com falha demonstrativa do Arquiteto.*

<details>
<summary>Ver a falha no Inspector</summary>

![Falha recuperável em uma etapa da equipe na prévia offline](docs/screenshots/v215-falha.png)

</details>

### Revisar, testar e aplicar

A entrega mostra **Revisão**, **Testes** e **Aplicação** como estados independentes. Uma revisão estática pode aprovar a proposta enquanto os testes seguem pendentes. **Concluir sem testes aprovados** registra a condição da entrega e o motivo. A aplicação continua sendo uma ação separada por arquivo, com verificação de conflitos antes da gravação.

![Entrega e proposta de alteração na Área de Trabalho, em prévia offline](docs/screenshots/v215-entrega.png)

![Aba Testes com o estado da validação e a opção de concluir sem testes aprovados, em prévia offline](docs/screenshots/v215-testes.png)

Os testes de projeto rodam com autorização dentro de um contêiner Docker sem rede e com a cópia montada somente para leitura. Há runners para Node.js, Python, Java, Go, Rust, C# e COBOL, sujeitos aos requisitos de cada projeto. Para HTML e Canvas, prepare o navegador Docker pela proposta. O Chromium verifica carregamento, erros JavaScript, recursos locais e dimensões do Canvas. Para testar interações, descreva os casos em `ophiuchus.browser-tests.json`. [Roteiros e limitações](BROWSER_TESTING.md) · [Guia de projeto local](LOCAL_PROJECT.md).

## Chat e imagens

O **Console** responde localmente a perguntas sobre o próprio Ophiuchus, as horas e contas simples, sem chamar um modelo. Pode pedir mais detalhes para solicitações vagas e encaminhar os demais pedidos à IA direta ou à equipe conforme a intenção e o contexto. Em **Histórico de conversas**, busque pelo título, filtre por projeto, retome um chat ou exclua uma conversa.

![Demonstração animada de respostas locais no Console, histórico e acesso à geração de imagens](docs/showcase/chat.gif)

![Console com o painel de histórico de conversas aberto](docs/screenshots/v215-historico.png)

No Console, anexe ou cole uma imagem para análise ou peça uma geração. A tela **Chat de imagens** também reúne essas operações. A análise usa Gemini. Para gerar, configure um modelo de imagem do Gemini, OpenAI ou OpenRouter. Você pode enviar a instrução diretamente ao gerador ou usar o modelo do Desenvolvedor para refinar o pedido, preservando o texto original.

![Chat de imagens na aba Analisar imagem](docs/screenshots/v215-imagens.png)

![Chat de imagens na aba Gerar imagem](docs/screenshots/v215-geracao.png)

## Dashboard e aparência

O **Dashboard** usa dados de execuções persistidas para mostrar resultados, testes e consumo de tokens quando o provedor relata essa informação. Em **Preferências visuais**, alterne entre **Foco** e **Engenharia**, ajuste tamanho do texto, densidade e painéis, e escolha entre **Papel**, **Lavanda**, **Crepúsculo**, **Grafite**, **Meia-noite**, **Oceano**, **Areia** e **Floresta**.

<details>
<summary>Ver o Dashboard</summary>

![Dashboard de métricas locais](docs/screenshots/v215-dashboard.png)

</details>

![Demonstração animada da troca entre os oito temas do Ophiuchus](docs/showcase/temas.gif)

<details>
<summary>Ver os oito temas lado a lado</summary>

![Preferências visuais com os oito temas](docs/screenshots/v215-temas.png)

</details>

As demonstrações de configuração, chat e aparência usam o aplicativo com API local. As da equipe e da retomada usam a prévia com dados demonstrativos.

## Desktop Windows (beta)

O aplicativo empacotado abre uma janela Electron e inicia seu próprio backend local. O estado fica em `%APPDATA%\Ophiuchus\state`. O atalho pode importar uma instalação web existente uma vez, preservando os dados já presentes no destino. A edição beta é distribuída como diretório portátil com binários sem assinatura. Mantenha o executável junto dos recursos da pasta.

```powershell
npm ci
node node_modules/electron/install.js
npm run build
npm run desktop:package
npm run desktop:install
```

O último comando instala o build local e atualiza o atalho do Ophiuchus. A validação em um segundo computador Windows continua pendente. [Empacotamento, migração e diagnóstico](DESKTOP.md).

## Desenvolvimento e dados locais

```bash
npm run build
npm run test:runtime
```

Execute o build primeiro. Os testes do host desktop usam a interface compilada em `dist/`. Use `npm run test:desktop` para rodar apenas as verificações do host e do processo do desktop.

- `src/` contém a interface React, o console, o dashboard e as configurações. `runtime/` contém a API Node.js, a orquestração, o cofre e os runners de teste.
- `desktop/` reúne o host Electron e os scripts de empacotamento. `docker/` contém as definições dos ambientes de teste.
- A instalação web mantém dados locais em `.ophiuchus-local/`. As credenciais ficam criptografadas no cofre. Mantenha a API e o Vite no loopback e revise o contexto antes de autorizar o envio. Provedores reais podem cobrar pelas chamadas.

[Histórico de versões](CHANGELOG.md) · Lucas ([@lukinha21](https://github.com/lukinha21)) · [LinkedIn](https://www.linkedin.com/in/lucas-silva-025583180)
