
# 🚀 Manual de Sobrevivência Git: `100agendamentos`

Fala time! Este é o nosso guia oficial de como vamos trabalhar juntos no desenvolvimento do projeto, garantindo que ninguém atropele o código do outro e que a nossa base permaneça organizada. Salvem este manual!

---

## 🛠️ 1. Configurando o Git (Apenas a primeira vez)
Antes de baixar o projeto para a sua máquina, rode estes dois comandos no terminal para que o Git saiba quem é você no histórico de alterações:


```bash
Bash
git config --global user.name "Seu Nome Completo"
git config --global user.email "seu_email_do_github@exemplo.com"
```

## 📂 2. Como começar a trabalhar (fluxo_inicial)
Depois que o Vini aceitar o seu usuário como colaborador no GitHub do projeto, siga estes passos para baixar o código para o seu computador:

Abra o terminal na pasta onde você costuma guardar os seus projetos de programação.

Baixe o projeto oficial executando o comando:


```bash
Bash
git clone https://github.com/Eusouovinii/100ResenhaGit.git
```
Entre na pasta que foi criada pelo Git:

```bash
Bash
cd 100agendamentos
```
## 🌿 3. Nossa Estrutura de Branches (organizacao_branches)
Nós nunca, EM HIPÓTESE ALGUMA, vamos commitar ou enviar código diretamente para a branch main. A main guarda o código sagrado que já foi testado e está funcionando 100%.

main: Código estável e finalizado de produção.

develop: O coração do projeto em desenvolvimento. É aqui que juntamos o trabalho de todo mundo diariamente antes de fazermos os testes finais.

feature_branches: Ramos temporários criados para construir uma função específica. Quando a função termina, ela é enviada para a develop e a branch é destruída.

## 🔄 4. O Fluxo Diário de Trabalho (fluxo_desenvolvimento)
Sempre que você for se sentar para programar uma funcionalidade nova, siga rigorosamente este passo a passo no seu terminal:

Passo A: Atualize seu código local
Garanta que você está trabalhando em cima da versão mais recente do projeto para evitar conflitos de código.

```bash
Bash
git checkout develop
git pull origin develop
```

Passo B: Crie a sua branch de função (criar_feature)
Crie uma branch nova com o nome da sua tarefa. Lembre-se da nossa regra1: sempre use camelCase ou underline_no_lugar_de_espacos.

```bash
Bash
# Exemplos de uso:
git checkout -b feature_tela_login
git checkout -b feature_api_usuarios
git checkout -b feature_bot_discord
```

Passo C: Salve o seu trabalho (Commits)
Conforme for alterando os arquivos, salve o progresso localmente usando o padrão Conventional Commits:

```bash
Bash
git add .
git commit -m "tipo(escopo): mensagem descritiva"
```

## 💡 Nossos Padrões de Commit (padrao_commits):

feat(...): Para novas funcionalidades. Ex: feat(login): adiciona botao do discord

fix(...): Para correção de bugs. Ex: fix(calendario): corrige quebra no layout

docs(...): Mudanças em documentação. Ex: docs(readme): atualiza manual do git

refactor(...): Mudança no código que melhora a estrutura sem alterar o comportamento.

Passo D: Envie para o GitHub
Terminou a sua tarefa por completo e testou na sua máquina? Envie a sua branch para o servidor na nuvem:

```bash
Bash
git push origin nome_da_sua_feature
```

## 👀 5. O Code Review (pull_request)
Depois de enviar a branch com o git push:

Vá até a página do nosso repositório no GitHub pelo navegador.

Você verá um alerta amarelo destacado escrito "Compare & pull request". Clique nele.

MUITO IMPORTANTE: Certifique-se de que a branch de destino (base) está configurada como develop (nunca mande direto para a main!).

Escreva um breve resumo explicando o que você fez e clique em "Create pull request".

Copie o link desse Pull Request (PR) e mande no nosso grupo.

🧠 A Regra de Ouro da Equipe: Algum membro do time vai abrir o seu código, fazer o code_review para garantir que a funcionalidade está rodando, conferir se a nossa regra1 de nomenclatura foi seguida e dar o Approved. Só depois disso o código é mesclado na develop!

## 🧹 6. Como as Branches são Apagadas? (limpeza_branches)
Para evitar que o projeto vire uma bagunça de ramificações antigas, nós apagamos as branches de funcionalidades assim que elas são mescladas com sucesso na develop. O processo acontece em duas etapas:

🌐 Na Nuvem (GitHub)
Assim que o avaliador aprova o Pull Request e clica no botão verde "Merge pull request" no site do GitHub, um botão cinza escrito "Delete branch" aparecerá logo ao lado. O próprio revisor clica ali para limpar o servidor na nuvem.

💻 Na sua Máquina Local (Seu computador)
A branch sumiu da nuvem, mas ainda continua no seu computador. Para limpar seu terminal local e mantê-lo atualizado, execute estes três comandos rápidos após ter seu PR aprovado:

Volte para a branch de desenvolvimento e puxe as atualizações (que agora já contêm a funcionalidade que você acabou de criar):

```bash
Bash
git checkout develop
git pull origin develop
```

Limpe os rastros e sincronize as branches que foram apagadas na nuvem:

```bash
Bash
git fetch --prune
```
Apague a branch local com segurança (o -d minúsculo garante que o Git só apague se o código foi realmente salvo na develop):

```bash 
Bash
git branch -d nome_da_sua_feature
```