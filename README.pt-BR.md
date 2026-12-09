### Olá, eu sou o Jonas

[English](README.md) · **Português**

Engenheiro full-stack de Curitiba, trabalhando com **TypeScript, .NET, infraestrutura e DevOps**. Construo e opero produtos SaaS de ponta a ponta: APIs, mensageria em tempo real, filas, frontends web e mobile e os clusters Kubernetes onde tudo roda.

- Desenvolvo o **ChatLabel** na **Hubcon**, um SaaS de mensageria omnichannel de alta escala (.NET, React, Node.js, Go, k3s)
- Disponível para **vagas remotas** e **projetos freelance**: [jonasbpa.dev](https://jonasbpa.dev/pt/) · [jbpa28@gmail.com](mailto:jbpa28@gmail.com) · [LinkedIn](https://www.linkedin.com/in/jonasbpa/)

#### Stack

**Backend:** NestJS · .NET · Node.js · Bun · Go · Rust (reescrita do gateway) · Python · Socket.IO · BullMQ · RabbitMQ\
**Frontend:** React · Vite · TanStack · Redux · React Native / Expo  
**Dados:** PostgreSQL · MariaDB · MongoDB · Redis · Prisma · TypeORM  
**Infra:** Docker · Docker Swarm · Kubernetes / k3s · GitHub Actions · AWS · Azure · Oracle Cloud · Cloudflare  
**Mensageria:** WhatsApp Cloud API · Baileys · Whatsmeow · Telegram · Instagram · Facebook · Infobip  
**Desktop e jogos:** C++ · C# · Dear ImGui

#### Código aberto

- [Facilitu](https://github.com/jonasbpa/facilitu). Planejador financeiro auto-hospedado para famílias brasileiras, com orçamentos e faturas de cartão. A sincronização via Open Finance da Pluggy e o assistente de IA são opcionais. Feito com NestJS, React, Expo e PostgreSQL. Licença AGPL-3.0-or-later, com imagens no GHCR e [notas de lançamento no GitHub](https://github.com/jonasbpa/facilitu/releases).
- [orca-messenger-relay](https://github.com/jonasbpa/orca-messenger-relay). Gateway auto-hospedado que conecta Telegram e WhatsApp a bots do Orca. A versão atual usa NestJS e Go. A [reescrita em Rust](https://github.com/jonasbpa/orca-messenger-relay/pull/1) está em andamento, com conectores plugáveis, exemplos em Go e Node.js e assinatura via Standard Webhooks.
- [db-backup](https://github.com/jonasbpa/db-backup). [Container em desenvolvimento](https://github.com/jonasbpa/db-backup/pull/1) para backups do PostgreSQL criptografados com age em armazenamento compatível com S3, como Cloudflare R2. Inclui backups opcionais de Redis, arquivos e objetos S3, além de verificação, retenção, restauração e alertas do Healthchecks.io.

Também criei o [json-to-postgresql](https://github.com/jonasbpa/json-to-postgresql), uma CLI em Bun que importa coleções JSON para o PostgreSQL e detecta os tipos das colunas.
