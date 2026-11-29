<p align="center"><img src="docs/assets/logo.svg" width="150" alt="Logo do MilizOS"></p>
<h1 align="center">MilizOS</h1>
<p align="center"><b>O Linux em que tudo é commit.</b></p>
<p align="center">
<a href="https://github.com/Daniel-Pereira-Linux/milizos/releases/latest">Baixar a ISO</a> ·
<a href="https://milizos.com.br/">Site</a> ·
<a href="docs/MANUAL.md">Manual</a> ·
<a href="docs/ARQUITETURA.md">Por baixo do capô</a> ·
<a href="docs/ADMINISTRADOR.md">Administrador</a> ·
<a href="CHANGELOG.md">O que mudou</a> ·
<a href="CONTRIBUTING.md">Como colaborar</a> ·
<a href="https://github.com/Daniel-Pereira-Linux/milizos/issues/new/choose">Relatar um problema</a>
</p>

---

O **MilizOS** é uma distribuição Linux baseada em Fedora em que **a máquina inteira tem
histórico**: sistema, arquivos pessoais e logs. Você pode mexer em qualquer coisa, e
qualquer coisa volta a uma versão anterior, como em um repositório git: na sua máquina,
tudo é commit. A versão 2.1.0 completa a comparação com ramos, bisect, blame, push, clone
e pontos assinados.

O sistema é totalmente gravável e não tem comandos próprios para decorar: as ferramentas
são as originais. Ele vem pronto para quem opera e defende redes, com ferramentas e perfis
de instalação para SOC, engenharia de redes e sensor IDS. O que mudou em cada versão está
no [CHANGELOG](CHANGELOG.md).

| | |
|---|---|
| Base | Fedora 44 (x86-64), GNOME, SELinux em *Enforcing* |
| ISO | 3,3 GB, híbrida: BIOS e UEFI, com Secure Boot |
| Memória | roda em **4 GB de RAM** (swap comprimido em zram) |
| Instalador | próprio, gráfico e desassistido; btrfs, xfs ou ext4; LUKS2 opcional |
| Perfis | SOC, Engenharia de Redes, Sensor (IDS sem interface gráfica) |

## Heloisa: a máquina do tempo

Um aplicativo gráfico que volta **qualquer coisa** a uma versão anterior.

![Heloisa: linha do tempo](docs/assets/heloisa-linha-do-tempo.png)

- **A máquina inteira.** Cada *ponto* congela o sistema (`/`, `/etc`, `/usr`, `/var`), os
  arquivos pessoais (`/home`) e os logs. Pontos nascem sozinhos de hora em hora, na
  primeira inicialização do dia e antes de cada transação do `dnf`.
- **Qualquer arquivo ou pasta.** Navegue por todo o sistema, veja todas as versões que um
  caminho já teve, compare com um diff colorido e traga de volta: no lugar ou como cópia.
  Inclusive o que foi apagado.
- **Sem reiniciar.** Um arquivo ou pasta volta na hora. Se um serviço está escrevendo
  nele (um banco de dados, por exemplo), a Heloisa avisa e oferece parar, voltar e religar.
- **Voltar nunca apaga.** Antes de qualquer volta, o estado atual vira um ponto. Dá para
  desfazer o desfazer.
- **Pelo menu de boot.** O GRUB lista os 15 pontos mais recentes, cada um com o seu kernel.
- **Resgate pela mídia.** Se nem o GRUB sobrou, a Heloisa no pendrive restaura um ponto e
  reconstrói o boot.

Novo na 2.1.0, o resto do git para a máquina:

| No git | Na Heloisa |
|---|---|
| mensagem de commit | cada ponto traz um **resumo automático** do que mudou |
| `git blame` | **Quando mudou?** mostra entre quais pontos um arquivo mudou |
| `git bisect` | **Procurar o que quebrou** acha o ponto em que o problema entrou |
| `git branch` | **Ramos da máquina**: sistemas paralelos, também no menu de boot |
| `git worktree` | **Experimentar um ponto** em um terminal, sem voltar nada |
| `git push` | **Enviar os pontos** para outro disco ou servidor por SSH |
| `git clone` | **Clonar a máquina** pela mídia, a partir de um ponto enviado |
| `git tag -s` | **Selar um ponto**: hash de tudo, assinado |

E um **alarme de ransomware**: reescrita em massa dos arquivos pessoais gera aviso e
protege o último ponto bom.

![Heloisa avisando que um serviço está escrevendo no arquivo](docs/assets/heloisa-arquivo-em-uso.png)

Nada é formato próprio: os pontos são snapshots btrfs, montados somente leitura em
`/.heloisa`, legíveis com `ls`, `diff` e `cp`.

## Pandora: caixas Linux descartáveis

Debian, Kali, AlmaLinux, Ubuntu, Fedora, Arch, Rocky, openSUSE, Alpine ou Parrot rodando
dentro do MilizOS, em contêineres sem root.

- **Atalho automático.** Instalou um programa na caixa (pelo app ou com o `apt`/`dnf`/`pacman`
  dela) e ele aparece no menu do GNOME, rodando dentro da caixa.
- **Dois modos de rede.** *Isolada*: só sai para a internet; rede local, host e endereços
  privados são recusados, e a pasta pessoal é separada. *Ponte*: usa a rede do host, para
  ferramentas que precisam enxergar a rede.
- **Pontos da caixa.** Congele a caixa antes de uma mudança arriscada e volte em segundos,
  programas e pasta pessoal.
- **Destruiu, sumiu.** Apagar a caixa leva os programas, os atalhos, os pontos e a pasta
  dela. O sistema base não é tocado.

As caixas são podman comum: `podman ps` e `distrobox enter` funcionam.

![Pandora com uma caixa isolada](docs/assets/pandora-caixas.png)

## Atualiza sozinho

Um serviço diário busca no repositório do projeto as correções da Heloisa, da Pandora e do
instalador. A Heloisa cria um ponto antes: toda atualização tem volta.

## Por baixo do capô

![Arquitetura](docs/assets/arquitetura.svg)

Disco, boot, snapshots, rede das caixas e atualização, explicados em
[docs/ARQUITETURA.md](docs/ARQUITETURA.md).

O [manual](docs/MANUAL.md) descreve os dois em detalhe, incluindo os limites.

## Para quem opera e defende redes

Três perfis na instalação (SOC, Engenharia de Redes e Sensor) e as ferramentas organizadas
por função no menu do GNOME.

| Categoria | Exemplos |
|---|---|
| Tráfego e captura | Wireshark, tcpdump, tshark, ngrep, tcpflow, tcpreplay, mitmproxy, argus, nfdump |
| Detecção e monitoramento | Suricata, fail2ban, auditd, osquery, sysdig, glances |
| Descoberta e varredura | nmap, masscan, zmap, arp-scan, fping, dnsrecon, gobuster, ffuf |
| Diagnóstico de rede | mtr, iperf3, trippy, bandwhich, gping, ethtool, bpftrace |
| Engenharia de redes | FRR, BIRD, ExaBGP, Ansible, Netmiko, Scapy, WireGuard, strongSwan |
| Forense e análise de malware | Sleuth Kit, YARA, ClamAV, binwalk, rizin, bulk_extractor, ddrescue |
| Senhas e criptografia | hashcat, John the Ripper, hydra, medusa, crunch |
| Redes sem fio e rádio | aircrack-ng, Kismet, hcxtools, GNU Radio, rtl-sdr, HackRF |
| Auditoria e hardening | OpenSCAP, Lynis, AIDE, trivy, rkhunter, testssl |

Só entra na ISO o que existe nos repositórios do Fedora; o que falta (Metasploit e Burp
Suite, por exemplo) roda em uma caixa Kali da Pandora.

## Baixar e instalar

1. Baixe a ISO em [Releases](https://github.com/Daniel-Pereira-Linux/milizos/releases/latest).
   A ISO passa do limite de 2 GB por arquivo do GitHub, então vai em duas partes. Junte e confira:
   ```bash
   curl -fL --remote-name-all "https://github.com/Daniel-Pereira-Linux/milizos/releases/download/v2.1.0/MilizOS-2.1.0-x86_64.iso.part-0[0-1]" "https://github.com/Daniel-Pereira-Linux/milizos/releases/download/v2.1.0/MilizOS-2.1.0-x86_64.iso.sha256" \
     && cat MilizOS-2.1.0-x86_64.iso.part-* > MilizOS-2.1.0-x86_64.iso \
     && sha256sum -c MilizOS-2.1.0-x86_64.iso.sha256 && rm MilizOS-2.1.0-x86_64.iso.part-*
   ```
2. Grave em um pendrive:
   ```bash
   sudo dd if=MilizOS-2.1.0-x86_64.iso of=/dev/sdX bs=4M status=progress oflag=sync
   ```
3. Inicie pelo pendrive. O instalador abre sozinho no modo live.

Requisitos: x86-64, 4 GB de RAM, 30 GB de disco.
Para a Heloisa funcionar, mantenha o btrfs sugerido pelo instalador.

## Colaborar e relatar problemas

- **Achou um problema ou testou em um computador real?**
  [Abra uma issue](https://github.com/Daniel-Pereira-Linux/milizos/issues/new/choose): há
  um formulário para cada caso.
- **Vulnerabilidade de segurança?** Não abra issue pública; siga a
  [política de segurança](SECURITY.md).
- **Quer mexer no código?** Adicionar uma ferramenta é editar uma linha; a Heloisa e a
  Pandora são Python com GTK4. O [guia de contribuição](CONTRIBUTING.md) tem a receita de
  cada um.
- **Quem cuida do quê** está em [MAINTAINERS](MAINTAINERS): um mantenedor geral e até
  quatro mantenedores de área. Há vagas abertas.

## O que foi testado

Testado em QEMU/KVM com 4 GB de RAM: boot live, instalação em btrfs, a Heloisa de ponta a
ponta (pontos, voltar arquivo, pasta e sistema, volta pelo GRUB, ramos, busca do que
quebrou, envio para outro disco, clone, selo e alarme) e uma caixa isolada da Pandora com
atalho automático e pontos. A lista completa, com o que **ainda não** foi testado, está
em [docs/PROBLEMAS-CONHECIDOS.md](docs/PROBLEMAS-CONHECIDOS.md). Não foi testado em hardware real.

## Licença e avisos

Código sob [GPL-3.0-or-later](LICENSE); arte e identidade visual sob CC-BY-SA-4.0. Os
pacotes incluídos na ISO mantêm as próprias licenças.

O MilizOS é baseado no Fedora Linux, mas é um projeto independente, sem vínculo com o
Projeto Fedora ou a Red Hat. Use as ferramentas de segurança apenas em sistemas e redes
que você tem autorização para testar.

## Apoie o projeto

O MilizOS é feito por uma pessoa só, no tempo livre. Se ele te ajudou, pague um café:
**Pix, chave e-mail `danielmaraboo@gmail.com`**.

## Autor

Criado e mantido por **Daniel Pereira da Silva**, mantenedor geral do MilizOS e mantenedor
da documentação em português do kernel Linux ·
[linkedin.com/in/danielpereira-linux](https://www.linkedin.com/in/danielpereira-linux/)
