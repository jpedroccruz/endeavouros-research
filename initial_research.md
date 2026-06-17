## Pesquisa Inicial - EndeavourOS

### 1. Histórico, base do sistema, criadores e versão atual
O EndeavourOS surgiu em 2019, após o fim do Antergos, com a proposta de manter a comunidade e oferecer uma distribuição leve, baseada em Arch Linux. O projeto afirma explicitamente que não é um clone do Antergos, mas uma distro própria com foco em uma experiência próxima do Arch.

Os nomes citados oficialmente como criadores/iniciadores do projeto são Bryan Poerwoatmodjo, Johannes Kamprad, Fernando Omiechuk Frozi e Manuel.

A imagem ISO atual destacada no site oficial é a Titan Neo, anunciada em 01/05/2026.

Fonte confiável: [About us - EndeavourOS](https://endeavouros.com/about-us/), [Titan Neo release - EndeavourOS](https://endeavouros.com/news/titan-neo-with-some-fixes-and-upstream-updates-is-available/)

### 2. Processo de instalação
A instalação do EndeavourOS é feita por meio de uma mídia Live com o instalador gráfico Calamares. O projeto também mantém opções de instalação offline e online, além de documentação própria de ajuda e instalação.

Na prática, o processo costuma ser: iniciar pela ISO, abrir o instalador, escolher idioma, teclado, fuso horário, partições e ambiente de desktop, e então concluir a cópia do sistema para o disco.

Fonte confiável: [Help - EndeavourOS](https://endeavouros.com/help/), [Titan Neo release - EndeavourOS](https://endeavouros.com/news/titan-neo-with-some-fixes-and-upstream-updates-is-available/)

### 3. Sistema de arquivos e estrutura de dados de busca
O EndeavourOS não possui um único sistema de arquivos “nativo” obrigatório. Por ser baseado em Arch Linux e no kernel Linux, ele suporta os sistemas de arquivos usuais do ecossistema Linux, como ext4 e Btrfs.

Para a busca de informação na memória secundária, isso depende do sistema de arquivos escolhido:
- no ext4, a organização usa inodes e indexação de diretórios com HTree;
- no Btrfs, a estrutura central usa B-trees e copy-on-write.

Ou seja, a distro em si não define uma estrutura própria de armazenamento; ela herda o funcionamento do kernel e do filesystem escolhido na instalação.

Fonte confiável: [File systems - Arch Wiki](https://wiki.archlinux.org/title/File_systems), [Ext4 - Arch Wiki](https://wiki.archlinux.org/title/Ext4), [Btrfs - Arch Wiki](https://wiki.archlinux.org/title/Btrfs), [Filesystems in the Linux kernel](https://docs.kernel.org/filesystems/index.html)

### 4. Suporte à multiprogramação e escalonamento
O suporte à multiprogramação vem do kernel Linux. O escalonador padrão para tarefas comuns é o CFS (Completely Fair Scheduler), que tenta distribuir o tempo de CPU de forma justa entre os processos.

Além dele, o Linux também oferece políticas como SCHED_BATCH, SCHED_IDLE e as políticas de tempo real SCHED_FIFO e SCHED_RR.

Fonte confiável: [CFS Scheduler - Linux kernel docs](https://docs.kernel.org/scheduler/sched-design-CFS.html)

### 5. Sincronização e threads
O EndeavourOS herda do kernel Linux os mecanismos de controle de concorrência. Entre os principais estão mutexes, spinlocks, seqlocks e futexes.

Esses mecanismos são usados para proteger recursos compartilhados entre threads e processos, evitando condições de corrida e problemas de sincronização.

Fonte confiável: [Locking - Linux kernel docs](https://docs.kernel.org/locking/)

### 6. Gestão da memória principal e memória virtual
A gestão da memória principal também é responsabilidade do kernel Linux. O subsistema de memory management usa memória virtual com page tables, page cache, swap, allocators e mecanismos de reclaim.

Na prática, isso permite que o sistema use RAM e swap de forma dinâmica, fazendo paginação e controle de páginas conforme a demanda dos processos.

Fonte confiável: [Memory Management Documentation - Linux kernel docs](https://docs.kernel.org/mm/)

### 7. Gestão de dispositivos de entrada e saída
A gestão de E/S no EndeavourOS é feita pelo kernel Linux, por meio do modelo de drivers e de subsistemas como USB, PCI, input, áudio, armazenamento e rede.

O EndeavourOS adiciona ferramentas e pacotes de usuário, mas a base de entrada e saída vem do kernel e dos drivers Linux.

Fonte confiável: [Driver implementer’s API guide - Linux kernel docs](https://docs.kernel.org/driver-api/)

### 8. Interface com o usuário
Sim, o EndeavourOS tem interface gráfica. O projeto atualmente destaca o KDE Plasma como ambiente principal nas imagens mais recentes, e o instalador gráfico Calamares é usado para a instalação.

A distribuição também é conhecida por oferecer opções de desktop e window manager no ecossistema do projeto, mas a interface gráfica mais evidente no material atual é o Plasma.

Fonte confiável: [About us - EndeavourOS](https://endeavouros.com/about-us/), [Help - EndeavourOS](https://endeavouros.com/help/)