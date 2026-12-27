<img src="banner.jpg" alt="Kirill Shevchenko, GitByte. PHP backend engineer for applications already in use. Illustration: a timber wall in which one block is being replaced by a green one." width="100%">

I take over PHP and MySQL applications that other people wrote, and replace the risky parts one at a time while the rest keeps running. I also connect outside services and look for the reasons behind slow queries.

I work from Podgorica, Montenegro, as GitByte. I am open to remote contracts and roles.

**[Site and case studies](https://byteadria.github.io)** · [LinkedIn](https://www.linkedin.com/in/lifetrue) · hello.gitbyte@gmail.com

## Database changes and legacy PHP

- [**garden-office-migration**](https://github.com/Vimpil/garden-office-migration): an old PHP application replaced page by page, with a database change while the old and the new code are both writing. Demonstration.
- [**migration-rehearsal**](https://github.com/Vimpil/migration-rehearsal): tries a MySQL or MariaDB schema change on a throwaway server and reports what it blocks, breaks and loses. Its answers about waiting could be judged by measurement in 53 of 100 cases and agreed in those. Demonstration.
- [**mariadb-query-optimization-lab**](https://github.com/Vimpil/mariadb-query-optimization-lab): common SQL advice, tested on 2 million invented orders. One index took a query from 4,147.6 ms to 72.6 ms. Other advice made things slower, and those results are there too.

## APIs, integrations and reliability

- [**borrowed-data**](https://github.com/Vimpil/borrowed-data): what visitors see while an outside API is slow, broken or silent. Six ways measured on a real web server, and a small PHP library for Redis. For the visitors, Laravel's own cache did just as well, and the page says so. Demonstration.
- [**parcel-locker-events**](https://github.com/Vimpil/parcel-locker-events): events that arrive twice, late or in the wrong order. The tests kill the workers at random, and the result must still be right. Demonstration.
- [**library-api**](https://github.com/Vimpil/library-api): a Symfony 7.4 REST API with request mapping, Messenger handlers and 97 tests. Technical assignment.
- [**order-management-api-symfony**](https://github.com/Vimpil/order-management-api-symfony): Symfony 7.4, XML order import, outside price lookup with a fallback, Manticore search. Technical assignment.

Demonstrations are invented problems, built to show a method.

## Other work

| Repository | What it is |
|---|---|
| [chip8-emulator-rs](https://github.com/Vimpil/chip8-emulator-rs) | A virtual machine in Rust with an isolated core and 160 tests |
| [ai-agent-orchestration-showcase](https://github.com/Vimpil/ai-agent-orchestration-showcase) | My setup for local coding agents, built on [local-llm-loop](https://github.com/softwarewrighter/local-llm-loop) and [local-coder](https://github.com/gmarland/local-coder) by other authors |
| [whatsapp-media-crypto](https://github.com/Vimpil/whatsapp-media-crypto) | Encryption streams in PHP, checked against reference files. Experimental, not audited |
| [privacy-ai-gateway](https://github.com/Vimpil/privacy-ai-gateway) | Experiment: chat with a local language model. The server can read the messages |
| [eth-wallet-dashboard](https://github.com/Vimpil/eth-wallet-dashboard) | A small React page that reads an Ethereum wallet |

## What I use

**Everyday:** PHP, Symfony, MySQL, MariaDB, PHPUnit, API integrations.  
**On real projects:** Docker, Linux, Nginx, JavaScript, TypeScript, Angular, React, Python, Rust.  
**For smaller tasks:** Laravel, WordPress, Three.js.
