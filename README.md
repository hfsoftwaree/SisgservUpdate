<h1 align="center">SISGSERV</h1>

<p align="center">
  <b>Sistema de Gestão de Doações para Servidores DayZ</b><br>
  Sistema gratuito, cliente/servidor, multiusuário, com acesso LAN/WAN e controle de usuários.<br>
  Doações, seguros com vencimento automático, contas a pagar e a receber e demonstrativos de faturamento.
</p>

> [!NOTE]
> **Download temporariamente indisponível.**
> O sistema foi retirado das releases para uma atualização e **estará disponível
> novamente para download em breve**. Acompanhe as novidades pelo
> [Discord](https://discord.gg/Sfvm9TMRur).

<p align="center">
  <img src="docs/01-Principal.PNG" alt="Tela principal do SISGSERV" width="90%">
</p>

> 🟢 **Status:** ativo desde 01/2024 · 

> ℹ️ **Software gratuito** para baixar, instalar e usar. O código-fonte é proprietário e
> não está disponível publicamente. Veja a [licença de uso](LICENSE).

---

## 🔗 Links

- 💬 **Discord:** https://discord.gg/Sfvm9TMRur
- ⬇️ **Instalador (lado servidor):** https://github.com/hfsoftwaree/SisgservUpdate/releases/download/installer/Sisgserv_Servidor.exe
- ⬇️ **Instalador (lado cliente):** https://github.com/hfsoftwaree/SisgservUpdate/releases/download/installer/Sisgserv_Estacao.exe

---

## 📌 Sobre o projeto

O **SISGSERV** é um sistema **gratuito**, **cliente/servidor**, multiusuário, com acesso
**LAN/WAN**, voltado para o **controle de doações em servidores de DayZ**. Reúne em uma
única plataforma o cadastro de players, o lançamento de doações, o controle de seguros,
as contas a pagar e a receber (integradas) e a geração de demonstrativos de faturamento.

## 🌟 Diferenciais

### 1. Cadastro completo de player

Cada player possui um cadastro completo, o que facilita o gerenciamento da comunidade
e serve de base para doações, seguros, compartilhamentos e consultas.

<p align="center">
  <img src="docs/02-Cad-Player.PNG" alt="Cadastro de player" width="90%">
</p>

### 2. Lançamento de doações com controle automático de seguro

No lançamento da doação, o administrador informa **quem adquiriu o item** e **para quem
ele será registrado**. Também define se o item **exige seguro**: em caso afirmativo, o
sistema controla o **vencimento de forma automática**.

<p align="center">
  <img src="docs/03-Lcto-Donate.PNG" alt="Lançamento de doações" width="90%">
</p>

### 3. Compartilhamento de itens donate

Para servidores que desejam controlar o compartilhamento de itens donate entre players,
há um lançamento específico de compartilhamento de itens.

<p align="center">
  <img src="docs/04-Compartilhamento.PNG" alt="Lançamento de compartilhamento" width="90%">
</p>

### 4. Descubra o proprietário de qualquer item pelo ID

A consulta por **ID do item** permite identificar rapidamente quem é o proprietário,
além de consultar o **log de interação com veículos**.

<p align="center">
  <img src="docs/09-Busca-Proprietario.PNG" alt="Busca de proprietário por ID" width="90%">
</p>
<p align="center">
  <img src="docs/10-Log.PNG" alt="Log de interação com veículos" width="90%">
</p>

## ✨ Principais recursos

- 👤 **Cadastro completo de player** para melhor gerenciamento.
- 🎁 **Lançamento de doações / ocorrências**, com adquirente, beneficiário e controle de seguro.
- 🛡️ **Controle automático de vencimento de seguro.**
- 🤝 **Compartilhamento de itens donate.**
- 💰 **Contas a pagar e a receber** integradas.
- 🔍 **Consultas:** status do seguro por player (individual e geral), seguro vencido,
  player inativo, item por ID, log de veículos e faturamento.
- 📊 **Demonstrativo de faturamento** (e demonstrativo de resultado, será implantado).
- 🌐 **Acesso em rede local (LAN) e remota (WAN).**
- 🔐 **Controle de acesso por usuário:** login individual, perfis, manutenção de usuários
  e logoff de sessões.
- 💾 **Backup/restore**, configuração e limpeza do banco de dados, além de skins.

## 🖼️ Alguns screenshots

### Contas a pagar
<p align="center">
  <img src="docs/05-Ctas-Pagar.PNG" alt="Contas a pagar" width="90%">
</p>

### Consulta de seguro por player
<p align="center">
  <img src="docs/06-ConsSeg-Player.PNG" alt="Consulta de seguro por player" width="90%">
</p>

### Consulta geral de seguro vencido
<p align="center">
  <img src="docs/07-ConsSegGeral-Vencido.PNG" alt="Consulta geral de seguro vencido" width="90%">
</p>

### Player inativo
<p align="center">
  <img src="docs/08-Player-Inativo.PNG" alt="Consulta de player inativo" width="90%">
</p>

### Faturamento
<p align="center">
  <img src="docs/11-Faturamento.PNG" alt="Demonstrativo de faturamento" width="90%">
</p>

### Backup e restauração
<p align="center">
  <img src="docs/12-Backup.PNG" alt="Backup e restore" width="90%">
</p>

### Manutenção de usuário
<p align="center">
  <img src="docs/13-Man_Usuario.PNG" alt="Manutenção de usuário" width="90%">
</p>

## 📋 Módulos do sistema

<details>
<summary><b>🔐 Login</b></summary>

- Login de usuário
</details>

<details>
<summary><b>🗂️ Menu Cadastro</b></summary>

- Perfil de usuário
- Servidor
- Tipo de lançamento
- MOD
- Tipo de item
- Item
- Banco
- Tipo de fornecedor
- Fornecedor
- Player
- Categoria
- Subcategoria
</details>

<details>
<summary><b>💰 Menu Lançamento</b></summary>

- Doação / ocorrências
- Compartilhamento de veículos
- Contas a pagar
- Contas a receber
</details>

<details>
<summary><b>🔍 Menu Consulta</b></summary>

- Status do seguro por player
- Seguro vencido
- ID Log
- Log de veículos
- Player inativo
- Demonstrativo de faturamento
- Demonstrativo de resultado *(a ser implantado)*
</details>

<details>
<summary><b>🌐 Menu Utilitário</b></summary>

- Link direto para o Steam Workshop
- Link direto para a página da Bohemia
- Link direto para os fóruns do DayZ
- Link direto para o Twitter do DayZ
</details>

<details>
<summary><b>🛠️ Menu Ferramentas</b></summary>

- Backup / Restore do banco de dados
- Configuração do banco de dados
- Controle de usuário
- Logoff de usuário
- Limpeza do banco de dados
- Skin (personalização visual)
</details>

<details>
<summary><b>❓ Menu Ajuda</b></summary>

- Dicas
- Últimas atualizações
- Verificar atualizações
- Conteúdo
- Envio de e-mail para o suporte
- Página da HF na internet
- Sobre o sistema
</details>

## 🛠️ Tecnologias e arquitetura

| | |
|---|---|
| **Linguagem / IDE** | Delphi 7 |
| **Banco de dados** | Firebird |
| **Arquitetura** | Cliente/servidor, multiusuário |
| **Acesso** | Rede local (LAN) e remota (WAN) |
| **Segurança** | Autenticação e controle de usuários |

O banco de dados fica centralizado no servidor, e as estações executam o aplicativo
cliente. Isso permite vários administradores trabalhando simultaneamente sobre as
mesmas informações, na rede local (LAN) ou remotamente (WAN).

## 🔒 Observações de segurança

Para utilizar o sistema em rede, siga as orientações abaixo.

> [!CAUTION]
> **Altere a senha padrão de login logo após a instalação. Este passo é indispensável.**
> Manter a senha padrão deixa o sistema e todos os dados da sua operação expostos
> a qualquer pessoa que conheça as credenciais iniciais.

### Acesso em rede (lado servidor)

Para que as estações cliente se conectem ao servidor, é necessário liberar a
**porta 3050** (porta padrão do Firebird) no Firewall do Windows:

- **Regra:** entrada (*Inbound*)
- **Protocolo:** TCP
- **Porta:** 3050

> [!IMPORTANT]
> **Recomendação: utilize uma VPN em vez de liberar a porta 3050 diretamente para a internet.**
> Com a VPN, os clientes acessam o servidor como se estivessem na rede local, e a porta
> do banco de dados não fica exposta publicamente.

Caso a liberação da porta seja inevitável, reduza o risco:

- Restrinja a regra de firewall aos **endereços IP conhecidos** dos clientes, em vez de liberar para qualquer origem.
- Mantenha o Windows **atualizado**.
- Utilize **senhas fortes** e crie um usuário para cada administrador, removendo os que não forem mais necessários.
- Faça **backups periódicos** (menu Ferramentas > Backup / Restore) e guarde uma cópia fora do servidor.

## ⚖️ Aviso legal e responsabilidades

### Software gratuito, uso por conta e risco

O **SISGSERV** é um software **gratuito** para baixar, instalar e usar, com
**código-fonte proprietário** (não disponibilizado). Ele é fornecido **"como está"**, sem
garantias de qualquer natureza, expressas ou implícitas. O uso é de **inteira
responsabilidade e por conta e risco do usuário**. Os termos completos estão no arquivo
[LICENSE](LICENSE).

O desenvolvedor **não se responsabiliza** por eventuais falhas (*bugs*) que possam causar
**perda de dados** ou outros prejuízos decorrentes do uso do sistema. Por isso, a
realização de **backups periódicos é de responsabilidade do usuário**.

Ao ser notificado sobre falhas, o desenvolvedor poderá analisá-las e corrigi-las, sem
compromisso de prazo. Para reportar um problema, utilize o
[Discord](https://discord.gg/Sfvm9TMRur).

### Proteção de dados e LGPD

O banco de dados é armazenado no ambiente do próprio usuário (servidor e estações
sob sua administração). Portanto, a **segurança das informações** e o **cumprimento da
Lei Geral de Proteção de Dados (LGPD, Lei nº 13.709/2018)** são de **responsabilidade
exclusiva de quem opera o sistema**, o que inclui:

- proteger o servidor, a rede e o acesso ao banco de dados;
- aplicar as orientações da seção [Observações de segurança](#-observações-de-segurança);
- tratar os dados pessoais dos players de acordo com a legislação vigente.

O desenvolvedor **não se responsabiliza por vazamentos de dados**, acessos indevidos ou
qualquer incidente de segurança decorrente da configuração, da infraestrutura ou da
operação do sistema pelo usuário.

---

<sub>© 2026 Hederson Finco. Software gratuito de código-fonte proprietário. Veja a <a href="LICENSE">licença de uso</a>.</sub>
