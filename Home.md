# Bem-vindo ao Domain-System (Cockpit) 🚀

O **Domain-System** não é apenas mais um sistema de gestão de clínicas. É uma plataforma **Event-Driven (Orientada a Eventos)** altamente modular, resiliente e desenhada sob os rigorosos princípios da arquitetura **SOLID**. 

Inspirado nas engrenagens de grandes ecossistemas (como o WordPress e sistemas operacionais de missão crítica), o projeto foi concebido para ser altamente escalável, permitindo que componentes sejam conectados ou desconectados em tempo real sem afetar o núcleo do sistema.

---

## 🏛️ Arquitetura em Camadas

A arquitetura do Domain-System é dividida em três pilares principais:

### 1. O Kernel (SystemAdmin) e o Event Dispatcher
No coração do sistema, não existe regra de negócio (Pacientes, Prontuários, Finanças). O Kernel atua puramente como um **Sistema Operacional**. Sua principal ferramenta é o **Event Dispatcher** (Despachante de Eventos).
- O Kernel não chama os módulos. Ele apenas "grita" eventos no sistema (ex: `router.register`, `admin.menu`, `appointment.created`).
- Os módulos (Plugins), que estão "escutando" essas frequências, reagem e injetam seus dados no Kernel. Isso garante **desacoplamento absoluto**.

### 2. O Ecossistema de Plugins (Módulos)
Cada funcionalidade do sistema (Triagem, WhatsApp, Prontuários, Jurídico) é um **Plugin**. 
Os plugins são independentes, injetam suas próprias rotas, menus e escutam eventos do Kernel.
- **Injeção de Dependências (DIP):** Os módulos usam Containers e Contratos (Interfaces) para realizar o "trabalho sujo" com o banco de dados via Padrão Repository (Ex: `WhatsAppProviderInterface`). O controlador nunca toca no banco de dados diretamente.

### 3. A Régua de Extensão (Plugin Pack)
Pensando na escalabilidade ilimitada, o sistema adotou a filosofia da "Régua de Extensão" (Hub). Em vez de entupir o Menu Principal do Kernel com dezenas de botões, o sistema prevê "Pacotes" (como o `clinic_pack`). O Pacote se conecta ao Kernel e, por sua vez, fornece *sub-tomadas* para os módulos médicos (Médicos, Pacientes, Histórico), organizando tudo em submenus elegantes.

---

## 🛡️ Resiliência e Segurança (Missão Crítica)

Como um sistema de saúde lida com dados críticos, implementamos ferramentas de proteção em nível de engenharia avançada:

### O Disjuntor (Circuit Breaker)
Se um plugin sofre um erro fatal (Ex: estouro de memória ou dependência corrompida), o sistema não tela branco. O **Disjuntor** entra em ação, captura o *Fatal Error*, joga o erro para o Painel de Supervisão e **Desativa o plugin problemático automaticamente**, permitindo que o resto do hospital continue funcionando perfeitamente.
- **Efeito Cascata:** Se o módulo "Pacientes" depender do módulo "Auth", e o "Auth" cair, o disjuntor entende a árvore de dependências e ejeta o "Pacientes" em cascata, salvando o boot do servidor.

### A Escotilha de Emergência (Emergency Hatch)
Caso uma falha de energia ocorra no núcleo de segurança (`Auth`), ativando o Disjuntor, os administradores não ficam trancados para fora. O Kernel ativa a **Rota de Fuga**. Ao acessar a URL, uma tela de terminal verde de emergência se abre, solicitando a `APP_KEY` do servidor, permitindo acesso provisório (Modo de Segurança) para o administrador religar os disjuntores.

### O Porteiro Global (ACL Centralizado)
Para manter os princípios **SOLID** (Single Responsibility Principle) e evitar código espaguete, os Controladores do sistema não verificam senhas nem cargos de usuários. A segurança é delegada 100% ao **Router (Roteador)**. O Roteador age como um Porteiro Global:
- Você declara de forma elegante na rota: `['admin', 'doctor']`.
- Se uma recepcionista tentar acessar, o Roteador cria uma barreira (Gatekeeper) e ejeta o usuário antes mesmo do Controlador e da Memória entrarem em ação.

---

## 📖 Como navegar na Wiki
*(Aqui você pode criar sub-páginas, por exemplo:)*
- **1. Guia do Desenvolvedor:** Como criar um Plugin do zero.
- **2. Entendendo o Injetor de Dependências.**
- **3. Como conectar uma IA via API (Hooks e Eventos).**

