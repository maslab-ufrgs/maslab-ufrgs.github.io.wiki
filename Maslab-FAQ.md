=Sobre usar o laboratórios (estrutura, contas nas máquinas, etc.) =

==Manutenção==

===Atualizações das máquinas===
:*Atualmente, a maioria das máquinas dos laboratórios está utilizando o sistema operacional Ubuntu, inclusive o servidor (máquina Gauss). Aconselha-se manter padronizado a distribuição em uso. 
:*Recomenda-se manter instaladas nas máquinas as versões LTS (Long Term Support), as quais são lançadas a cada dois anos e oferecem 3 anos de suporte para o Ubuntu Desktop e 5 anos para o Ubuntu Server. A última versão LTS para o Ubuntu é a 18.04. 
:*Para controle e manutenção das máquinas, principalmente dos servidores, é recomendado o uso de uma escala entre os bolsistas atuais do grupo (entre Iniciação Científica, mestrandos e doutorandos).
:*É indicada a habilitação da atualização automática de pacotes nos gerenciadores de atualizações dos sistemas:
::* Sistemas [http://pt.wikipedia.org/wiki/OpenSuSE OpenSuSE]:
:::# Acesse YaST -> Software -> Online Update Configuration;
:::# Selecione a opção "'''Automatic Online Update'''";
:::# Em "Interval", configure-o para "''daily''";
:::# Ative as opções "''Skip Interactive Patches''" e "''Agree with Licenses''".
::* Sistemas [http://pt.wikipedia.org/wiki/Ubuntu Ubuntu]:
:::# Acesse Sistema -> Administração -> Gerenciador de Atualizações -> Configurações -> Atualizações;
:::# Nas configurações de Atualizações do Ubuntu, ative as opções "'''Principais atualizações de segurança'''" e "'''Atualizações recomendadas'''";
:::# Nas configurações de Atualizações Automáticas, ative a opção "'''Verificando atualizações'''" e selecione a frequência "'''Diário'''".

===Atualização dos pacotes da servidora Gauss===

A atualização dos pacotes do servidor gauss deve ser feita regularmente. Para isso, basta executar os passos a seguir:

#Login na gauss: isso pode ser feito fisicamente (plugando um teclado na gauss) ou via ssh. De qualquer maneira, entre com o usuário maslab (ou outro com permissão de root).
#Atualizar lista de pacotes: <pre><nowiki>#</nowiki> apt-get update</pre>
#Upgrade dos pacotes: <pre><nowiki>#</nowiki> apt-get upgrade</pre>
#Checar se a máquina precisa ser reiniciada: <pre><nowiki>#</nowiki> checkrestart</pre> Caso o comando não seja encontrado, instale o pacote debian-goodies (# apt-get install debian-goodies). Quando a máquina precisa ser reiniciada, a saída do checkrestart apresenta algo como: "Found 10 processes using old versions of upgraded files" (além de outras informações).
#Reiniciar a máquina (se necessário): <pre><nowiki>#</nowiki> reboot</pre>

Note que todos os comandos devem ser executados com permissão de superusuário.

===Sincronização do relógio das máquinas===
A sincronização do relógio das máquinas é essencial para garantir o desempenho do NFS. Todas as máquinas devem estar com a sincronização ativada, especialmente a Gauss. Para ativar esta sincronização, siga os passos abaixo:

* Instale o ntpdate e o ntp:
<pre>sudo apt-get install ntpdate ntp</pre>

* Faça a sincronização inicial: 
<pre>sudo service ntp stop</pre>
<pre>sudo ntpdate ntp1.inf.ufrgs.br</pre>
<pre>sudo service ntp start</pre>

* Realizado este passo, o horário deve estar sincronizado. Entretanto, isto não garante que os horários estarão sempre atualizados. Para tanto, é necessário ativar o daemon do NTP. Edite o arquivo /etc/ntp.conf como sudo: 
<pre>sudo nano /etc/ntp.conf</pre>

* Com o arquivo aberto, comente as linhas que começam com "pool [...]" e insira os servidores NTP do INF. O resultado deve ser como abaixo:
<pre>[...]

# Specify one or more NTP servers.

# Use servers from the NTP Pool Project. Approved by Ubuntu Technical Board
# on 2011-02-08 (LP: #104525). See http://www.pool.ntp.org/join.html for
# more information.

#REMOVIDOS
#pool 0.ubuntu.pool.ntp.org iburst
#pool 1.ubuntu.pool.ntp.org iburst
#pool 2.ubuntu.pool.ntp.org iburst
#pool 3.ubuntu.pool.ntp.org iburst

#INSERIDOS
server ntp1.inf.ufrgs.br iburst
server ntp2.inf.ufrgs.br
server 127.127.1.0
fudge 127.127.1.0 stratum 10

[...]
</pre>

* Salve e feche o arquivo.
===Desinstalação do Avahi===
*Remova o avahi através do seguinte comando:
:<pre>sudo apt-get remove avahi-*</pre>
*Desative o dns local. Para isso, acesse o arquivo '''/etc/NetworkManager/NetworkManager.conf''', removendo a seguinte linha:
:<pre>dns=dnsmasq</pre>

===Cópias de segurança (ou ''backups'')===
:No término de cada semestre, é recomendada a realização de um ''backup'' dos programas e dados correspondentes aos projetos do grupo. Solicite à Profª Ana os dados relevantes para cópia em mídias removíveis (geralmente DVD's).

===Páginas HTML===
:Os pesquisadores diretamente envolvidos em um dado projeto encarregam-se de manter as respectivas páginas HTML atualizadas.
:*Para edição das páginas HTML, acesse o diretório maslab no servidor html.inf.ufrgs.br:
::<pre> sftp://usuário_inf@html.inf.ufrgs.br/www/maslab/public_html/</pre>

===Política de uso das máquinas===

:Em vista de uma maior comodidade para os usuários, geralmente atribui-se uma máquina a cada um, especialmente na sala de alunos de pós graduaçao (embora isso não seja regra). Assim, recomenda-se seguir a seguinte política para evitar-se perda de dados:
*:Executando Experimentos
::Para execução de processos durante intervalos de tempo longos (durante dias, por exemplo), aconselha-se deixar uma notificação em escrito, visivelmente, junto à máquina do usuário. Caso o processo seja executado em máquinas em uso por outros usuários, pede-se que o usuário da máquina seja devidamente cientificado sobre tal.
*:Limpeza e Organização do ''/home''
::Todas as máquinas do Maslab estão instaladas com sistema operacional Ubuntu Desktop. Além disso, o Maslab possui um servidor (Gauss), onde, além de backups e arquivos de interesse do laboratório, também estão centralizados os diretórios ''/home'' de todos os usuários do Maslab. Todas as máquinas, de ambos os laboratórios (203 e 204), estão configuradas para acessar os usuários cadastrados no servidor. Desta forma, qualquer usuário, com conta no servidor,  pode acessar seus dados em qualquer máquina do laboratório através do seu login.
::Embora esta estrutura facilite bastante a utilização dos laboratórios, algumas políticas de boas maneiras devem ser adotadas para evitar os transtornos causados pela falta de armazenamento em tempos passados. Entre elas estão:
:::*'''Downloads''': Recomenda-se realizar uma limpeza periodicamente no diretório ''/Downloads'' para evitar o acúmulo de arquivos desnecessários no servidor.
:::*'''Dropbox''': Deve-se tomar cuidado com os serviços de armazenamento na nuvem para não manter arquivos desnecessários. Recomenda-se apenas a sincronização de arquivos necessários pelo mesmo motivo do item anterior. 
:::*'''Lixeira''': A lixeira, muitas vezes, é responsável por consumir uma grande quantidade de espaço em disco. Recomenda-se esvaziá-la periodicamente.
:::* '''Backup''': Regularmente, faça uma cópia dos dados armazenados localmente.
::Com estas medidas espera-se reduzir a quantidade de arquivos desnecessários armazenados no servidor.

===Energia elétrica===

:Algumas máquinas dos laboratórios são estabilizadas por nobreak, como no caso da servidora Gauss. É importante verificar, periodicamente, o estado de funcionamento de cada nobreak. Teste o nobreak deixando-o desligado da energia elétrica durante 5 a 10 minutos. Considere os casos:
:*Se o nobreak não segurou carga no instante em que foi desligado da energia elétrica, provavelmente esteja na hora de trocá-lo por um novo. Antes de descartá-lo, recomenda-se deixá-lo desconectado de quaisquer equipamentos e conectado na rede elétrica por um período mínimo de 24 a 36 horas, e, decorrido este tempo, verificar se sua carga foi renovada. Se o nobreak continua sem segurar carga, é hora de retorna-lo para o dep. de patrimônio da UFRGS. Comunique a Profª Ana.
:*Se o nobreak segurou carga por poucos minutos, sua bateria deve estar com carga incompleta. Deixe-o desconectado de quaisquer equipamentos elétricos para recarregar sua bateria;
:*Se o nobreak segurou carga durante todo o intervalo de tempo, então o dispositivo está funcionando corretamente.

===Banco de BibTeX no Overleaf===
:As citações bibligráficas em formato BibTeX que, até janeiro de 2021 eram armazenadas numa pasta no Dropbox, passaram a ser armazenadas no Overleaf. '''LEIA ATENTAMENTE O ARQUIVO README QUE ESTÁ NO OVERLEAF''' Tem permissão de uso apenas os alunos que de fato estão em fase de escrita de monografia. Neste caso é dada permissão de leitura e/ou de edição; este acesso deve ser solicitado a mim (Ana). A seguinte convenção para os arquivos do tipo bib que estão no Overleaf:
:* Os registros são ordenados lexicograficamente pela letra inicial do primeiro autor da referida publicação.
:* Cada arquivo .bib conterá um sub-conjungo de registros. O arquivo AL.bib contém os registros de todas as publicações cujo nome do primeiro autor inicia entre A e L, enquanto que o arquivo MZ.bib agrupa registros em que a inicial é entre M e Z. Strings comuns estão definidas no arquivo StringDefs.bib; as entradas temporárias (por ex. artigos submetidos mas não ainda aceitos, ficam no temp.bib). Por fim, '''o arquivo OURS.bib contém todas as entradas que tem um de nós do MasLab como autor(es)'''.
:Para a inserção de um registro BibTeX, pode-se proceder da seguinte maneira:
:# Verifique a letra inicial do autor principal da publicação cujo registro está a ser inserido. Isso definirá em qual arquivo o registro será inserido.
:# Faça uma busca pela citação LaTeX correspondente ao registro (o formato a ser seguido para este tipo de citação está definido em [[#Como criar uma entrada (demais publicações - regra geral)]]) no arquivo onde se deve inseri-lo. Esse passo evita uma duplicação de uma entrada existente.

===Limpeza dos laboratórios===

:Normalmente, a limpeza de todos os laboratórios é feita por serviço terceirizado. Observar que
:*diariamente ocorre a troca das sacolas de lixo dos laboratórios;
:*a limpeza do laboratório se dá uma vez por semana;
:*os laboratórios tendem a ser limpos em horários em que eles não estão (muito) ocupados. Em épocas onde os laboratórios são muito frequentados, estes costumam ficar mais sujos, e, por causa da constante presença de pessoas, também podem ter sua frequência de limpeza alterada. Se essa situação acontecer, comunique a Profª Ana para que se possa solicitar limpeza dos laboratórios.

===Outras questões===
:Para qualquer outro problema não endereçado, direta ou indiretamente, pelos pontos acima, contate, assim que possível, a Profª Ana, para que se possa viabilizar uma solução.

==Contas de usuário==

===Como obter minha conta no servidor do Maslab? (como criar um usuário novo?)===

#Entre como usuário 'maslab' no servidor gauss (ou outro com permissão de administrador).
#:<pre>ssh maslab@gauss</pre>
#Adicione o novo usuário (substitua newusername pelo nome do usuário a ser adicionado):
#:<pre>sudo adduser newusername</pre>
#*Se tiver que personalizar o home, lembre de utilizar a opção --home.
#Finalmente, não esqueça que após adicionar contas de usuário, deve executar:
#:<pre>sudo make -C /var/yp</pre>

===Como remover contas antigas do servidor do Maslab? (como apagar um usuário?)===

#Atenção! Este procedimento só deve ser realizado com autorização da prof. Ana.
#Entre como usuário 'maslab' no servidor gauss (ou outro com permissão de administrador).
#Abra o arquivo /etc/deluser.conf:
#:<pre>sudo vi /etc/deluser.conf</pre>
#*Certifique-se de que as seguintes chaves do arquivo estão definidas com o valor zero: REMOVE_HOME (para não remover o home) e REMOVE_ALL_FILES (para não remover os arquivos de propriedade do usuário).
#Apague o usuário (substitua username pelo nome do usuário a ser apagado):
#:<pre>sudo deluser username</pre>
#Finalmente, não esqueça que após adicionar contas de usuário, deve executar:
#:<pre>sudo make -C /var/yp</pre>

==Como inserir/atualizar meus dados pessoais?==

Os membros do Maslab eventualmente necessitam de informações de outros participantes do grupo (números de CPF e telefone, por exemplo). Assim, no diretório ''/home/einstein/public'', há um arquivo chamado ''ourPersonalData.txt'', que armazena esse tipo de informação.

Para inserir/atualizar seus dados pessoais:

#Vá para o diretório public.
#:<pre> cd /home/einstein/public</pre>
#Utilize um editor de texto para inserir/atualizar seus dados.
#:<pre> vim ourPersonalData.txt</pre>

Lembre-se de manter estes dados '''sempre atualizados'''.

==Como instalar e configurar os serviços NIS/NFS no servidor Gauss?==

Informações importantes:
:*O processo de reinstalação do servidor só deve ser realizado sob conhecimento e autorização da prof. Ana.
:*Sempre que necessário reinstalar o servidor ''gauss'', utilize o Ubuntu Server em sua versão LTS mais recente.
:*Ao final do procedimento, se o servidor for novo, solicite à '''admrede''' que configure o DNS e o DHCP para atribuir o nome ''gauss'' e o endereço IP ''143.54.13.15'' ao endereço MAC do novo servidor.
:*Caso o servidor seja um HP ProLiant ML310e Gen8: o servidor possui dois discos que, por default, são configurados para trabalhar em RAID 0. Optou-se por desativar o RAID e utilizar os dois discos de forma independente. Para tanto, é necessário criar um array independente para cada disco (mesmo isto sendo contraintuitivo), através do Array Configuration Utility da HP (acessível em tempo de boot ao pressionar a tecla F5). Estas instriuções foram repassadas pelo suporte técnico da HP.
Para realizar o procedimento, siga as seguintes instruções:
#Desativação do servidor antigo:
#*Altere o arquivo '''/etc/hostname''', redefinindo o nome do servidor antigo como '''gaussbk''':
#:<pre>gaussbk</pre>
#*Altere o arquivo '''/etc/hosts''', substituindo as ocorrências de ''gauss'' por ''gaussbk':
#:<pre>127.0.1.1       gaussbk.inf.ufrgs.br      gaussbk&#10;143.54.13.15    gaussbk</pre>
#*Reinicie a máquina.
#Configurações iniciais no novo servidor:
#*Ative a sincronização do relógio, conforme descrito em [[#Sincronização do relógio das máquinas]].
#*Desative o '''avahi''', conforme especificado em [[#Desinstalação do Avahi]].
#*Atualize todos pacotes:
#:<pre>sudo apt-get update&#10;sudo apt-get upgrade&#10;sudo reboot</pre>
#*Instale os seguintes pacotes:
#:<pre>sudo apt-get install openssh-server&#10;sudo apt-get install ubuntu-desktop</pre>
#*Crie os diretórios que serão compartilhados:
#:<pre>sudo mkdir -p /home/gauss&#10;sudo mkdir -p /home/einstein</pre>
#*No arquivo '''/etc/adduser.conf''', altere a entrada DHOME de modo que novos homes sejam criados dentro de /home/gauss:
#:<pre>DHOME=/home/gauss</pre>
#*No arquivo '''/etc/hosts''', adicione as seguintes linhas (esta etapa é importante para aumentar a performance dos serviços, uma vez que ajuda a contornar problemas decorrentes do DNS):
#:<pre>127.0.0.1       localhost&#10;127.0.1.1       gauss.inf.ufrgs.br      gauss</pre>
#Configuração dos serviços NFS/NIS no novo servidor:
#:*Os comandos a seguir são destinados à configuração dos serviços NIS/NFS no servidor.
#:*Para configuração destes serviços no cliente, leia as instruções contidas no item [[#Como configurar minha máquina para acessar os serviços de NIS/NFS?]]
#:*A documentação do Ubuntu disponibiliza uma explicação mais detalhada da configuração dos serviços [https://help.ubuntu.com/community/SettingUpNFSHowTo NFS] e [https://help.ubuntu.com/community/SettingUpNISHowTo NIS] (sugere-se sempre que o NFS seja instalado antes do NIS).
##Configuração do servidor NFS:
##:*Instale o serviço:
##::<pre>sudo apt-get install nfs-kernel-server </pre>
##:*No arquivo '''/etc/exports''', adicione os diretórios compartilhados (detalhe importante: especificar a faixa de IPs da UFRGS ''143.54.13.0/24'' ao invés do domínio ''math'' confere um aumento significativo de performance, mas compromete a segurança; o ideal seria especificar cada máquina, porém isso exige que o exports seja atualizado cada vez que uma máquina for ligada; portanto, deve-se manter a faixa /24):
##::<pre>/home/gauss/    143.54.13.0/24(rw,sync,no_root_squash,no_subtree_check)&#10;/home/einstein/ 143.54.13.0/24(rw,sync,no_root_squash,no_subtree_check)</pre>
##:*Após qualquer alteração no arquivo '''/etc/exports''', execute:
##::<pre>sudo exportfs -ra</pre>
##:*Reinicie o serviço:
##::<pre>sudo service nfs-kernel-server restart</pre>
##Configuração do servidor NIS:
##:*Instale os serviços:
##::<pre>sudo apt-get install portmap nis</pre>
##::IMPORTANTE: durante a instalação será solicitado o ''NIS domain''. Deixe o campo em branco.
##:*No arquivo '''/etc/default/nis''', altere a chave de NISSERVER:
##::<pre>NISSERVER=master</pre>
##:*No arquivo '''/etc/yp.conf''', adicione:
##::<pre>domain math server gauss</pre>
##:*Reinicie o serviço:
##::<pre>sudo service portmap restart</pre>
##:*Execute o seguinte comando:
##::<pre> sudo /usr/lib/yp/ypinit -m </pre>
##::NOTA: Quando solicitado para informar os hosts, pressione Ctrl+D e confirme. Se encontrar alguma falha, repita a operação ou consulte o guia detalhado do Ubuntu. Ao final, a seguinte mensagem deve ser exibida: ''"gauss.inf.ufrgs.br has been set up as a NIS master server"''.
##:*Reinicie os seviços novamente:
##::<pre>sudo service portmap restart&#10;sudo service ypserv restart</pre>
##:*Após qualquer alteração (e.g. adduser), execute:
##::<pre>sudo make -C /var/yp</pre>
#Recuperação das contas de usuários no novo servidor:
#:*Crie os usuários existentes no atual servidor:
#::<pre>adduser newusername</pre>
#:*Logue-se como root (sudo -su) e, para cada usuário, copie os dados do antigo servidor utilizando o comando rsync:
#::<pre>rsync -u -r -t -o -p -g -v --progress -l root@gaussbk:/home/gauss/<USUÁRIO>/* /home/gauss/<USUÁRIO></pre>
#::IMPORTANTE: este processo deve ser repetido para cada usuário, individualmente, para garantir que o mesmo herde a propriedade dos arquivos. Isto ocorre porque o UUID de um usuário pode variar de uma máquina para a outra.
#:*Ainda como root, copie os arquivos do diretório einstein:
#::<pre>rsync -u -r -t -o -p -g -v --progress -l root@gaussbk:/home/einstein/ /home/einstein/</pre>
#::NOTA: os arquivos contidos na einstein compõem um sistema legado, pouco utilizado atualmente. Desta forma, os referidos arquivos não possuem um proprietário específico. Além do mais, suas permissões são bastante abrangentes.

==Como configurar minha máquina para acessar os serviços de NIS/NFS?==
:Em caso de necessidade de reinstalação e reconfiguração do Ubuntu desktop, instale a última versão LTS.
:Após isso: certifique-se que o nome da sua máquina é único na rede do INF. Nomes duplicados causam enormes problemas na configuração do NIS/NFS e acesso SSH. Para ver se o nome desejado é único na rede, dê um ping a partir de outra máquina:
::<pre>ping <nome_desejado></pre>
:Se não houver resposta, o nome desejado está livre para ser usado.
:'''Primeiros passos'''
#Ative a sincronização do relógio do computador, conforme descrito em [[#Sincronização do relógio das máquinas]].
#Desative o '''avahi''', conforme especificado em [[#Desinstalação do Avahi]].
:'''Configuração testada no Ubuntu 16.04 LTS e Ubuntu 18.04.1 LTS'''
#Atualização dos pacotes do sistema
#::<pre>sudo apt-get update&#10;sudo apt-get upgrade</pre>
#Instalação do serviço NFS
#:*Instale os pacotes necessários
#::<pre>sudo apt-get install rpcbind nfs-common</pre>
#:*Crie as rotas para montagem
#::<pre>sudo mkdir -p /home/gauss&#10;sudo mkdir -p /home/einstein</pre>
#:* Faça a configuração de montagem automática no '''/etc/fstab'''. Para isto, ADICIONE o conteúdo abaixo ao fim do arquivo /etc/fstab.
#::<pre>gauss:/home/gauss     /home/gauss     nfs  rw,vers=4,nosuid,nodev,noatime,rsize=32768,wsize=32768  0  0&#10;gauss:/home/einstein  /home/einstein  nfs  rw,vers=4,nosuid,nodev,noatime,rsize=32768,wsize=32768  0  0</pre>
#:*Adicione o nome e endereço ip do servidor ao fim do arquivo '''/etc/hosts'''
#::<pre>143.54.13.15 gauss.inf.ufrgs.br</pre>
#::'''certifique-se''' de que o endereço ip do servidor seja o mesmo do informado neste tutorial.
#:* Reinicie o serviço de rede:
#::<pre>sudo service network-manager restart</pre>
#:* Teste a montagem:
#::<pre>sudo mount -a</pre>
#::Se a montagem não puder ser realizada, o problema pode ser relacionado à versão do Ubuntu. Nesse caso, é necessário procurar uma nova solução para a versão em questão e atualizar o presente tutorial.
#Instalação e Configuração do NIS:
#:*Instale os pacotes necessários:
#::<pre> sudo apt-get install portmap nis&#10;</pre>
#::*A instalação deverá pedir para inserir o domínio NIS, cujo valor é:
#:::<pre>math</pre>
#::*Caso a instalação não peça essa entrada, edite o arquivo '''/etc/defaultdomain'''
#:::<pre>sudo nano /etc/defaultdomain</pre>
#:::e deixe-o apenas com este conteúdo
#:::<pre>math</pre>
#:*Altere o arquivo '''/etc/hosts.allow'''
#::<pre>sudo nano /etc/hosts.allow</pre>
#::inserindo o seguinte conteúdo:
#::<pre>rpcbind : 127.0.0.1&#10;portmap rpcbind : gauss</pre>
#:*Altere no arquivo '''/etc/nsswitch.conf'''
#::<pre>sudo nano /etc/nsswitch.conf</pre>
#::APENAS as entradas passwd, group e shadow para
#::<pre>passwd:         nis files&#10;group:          nis files&#10;shadow:         nis files</pre>
#:*Configure os serviços que irão utilizar o NIS
#::*Abra o arquivo '''/etc/passwd'''
#:::<pre>sudo nano /etc/passwd</pre>
#:::e adicione a seguinte linha ao fim do arquivo
#:::<pre>+::::::</pre>
#::*Abra o arquivo ''' /etc/group'''
#:::<pre>sudo nano  /etc/group</pre>
#:::e adicione a seguinte linha ao fim do arquivo
#:::<pre>+:::</pre>
#::*Abra o arquivo '''/etc/shadow'''
#:::<pre>sudo nano  /etc/shadow</pre>
#:::e adicione a seguinte linha ao fim do arquivo
#:::<pre>+::::::::</pre>
#:*Edite o arquivo '''/etc/yp.conf'''
#::<pre>sudo nano /etc/yp.conf</pre>
#::e adicione a seguinte linha
#::<pre>ypserver gauss</pre>
#:*Reinicie o serviço NIS
#::<pre>sudo service ypbind restart</pre>
#Teste se a configuração funcionou
#:<pre>su <meu_usuario></pre>
#:Onde 'meu_usuario' é o nome do usuário que está no servidor NIS e você deseja acessar. Caso a mensagem '''Unknown id: meu_usuario''' aparecer, é porque o cliente NIS não está corretamente configurado. Neste caso, os passos anteriores devem ser revistos.
#:*Se tudo estiver certo, digite o comando abaixo para retorna ao usuário 'maslab' e prosseguir com a configuração de acordo com a versão do sistema operacional.
#:<pre>exit</pre>
:'''Ubuntu 16.04 LTS'''
:O Ubuntu 16 possui um [https://bugs.launchpad.net/ubuntu/+source/rpcbind/+bug/1558196 bug] que impede o rpcbind (utilizado pelo ypbind) de ser iniciado em tempo de boot. 
#Para verificar a existência deste bug, utilize o seguinte comando:
#:<pre>sudo ypbind -debug</pre>
#*Se o bug existir, então deve aparecer a seguinte mensagem em uma das linhas do log: "Não foi possível registrar serviço: RPC: Impossível receber; errno = Conexão recusada".
#*Para contornar o bug, utilize o seguinte comando:
#:<pre>sudo systemctl add-wants multi-user.target rpcbind.service</pre>
#*Em seguida, reinicie o ypbind novamente:
#:<pre>sudo service ypbind restart</pre>
#Altere o arquivo '''/etc/lightdm/lightdm.conf'''
#:<pre>sudo nano /etc/lightdm/lightdm.conf</pre>
#:deixe-o com o seguinte conteúdo
#:<pre>[SeatDefaults]&#10;greeter-session=unity-greeter&#10;user-session=ubuntu&#10;greeter-show-manual-login=true&#10;allow-guest=false</pre>
#:Esta configuração irá oferecer a opção de inserir o nome do usuário desejado na tela de login. Além disso, ela desabilita a seção do usuário convidado.
#*Reinicie o computador para que as configurações da tela de login sejam efetuadas.
#:<pre>sudo reboot</pre>
#Observação: 
#*Caso haja falha durante o login no modo gráfico e seja exibida a mensagem "Failed to start session", pode ser necessário reinstalar o ubuntu-desktop ([https://itsfoss.com/failed-to-start-session-ubuntu-14-04/ referência]). Para tanto, execute o seguinte comando no terminal: 
#:<pre>sudo apt-get install --reinstall ubuntu-desktop</pre>
#* Em seguida, reinicie o computador.
#* Se ainda assim não funcionar, efetue o login com seu usuário pelo terminal (Alt+F1) e, em seguida, reinicie o computador.
:'''Ubuntu 18.04.1 LTS'''
:Devido a um [https://wiki.archlinux.org/index.php/NIS#Attention_on_Systemd_V235_since_10.2F2017 problema] com o sandbox systemd-logind, todas as conexões IP de e para o serviço systemd-logind agora são negadas. Isso fará com que haja falhas ao efetuar o login, mesmo que yptest funcionem conforme o esperado e também causem falha total de accounts-daemon.
::'''Solução 1''': Essa solução sobrevive a uma atualização do conjunto de ferramentas do systemd e continua funcionando após uma reinicialização. No entanto, ele substitui todas as configurações no arquivo de unidade fornecido systemd, o que pode causar problemas ao longo do caminho se outras configurações não relacionadas forem alteradas no fluxo ascendente. Também abre o acesso a qualquer endereço IP, o que não é recomendado.
:::*Substitua o arquivo padrão do sistema '''systemd-logind.service''' por uma versão local modificada
:::<pre>sudo cp -a /lib/systemd/system/systemd-logind.service /etc/systemd/system&#10;sudo nano /etc/systemd/system/systemd-logind.service</pre>
:::*Em seguida comente a linha IPAddressDeny=any no arquivo
:::<pre>#IPAddressDeny=any</pre>
::'''Solução 2''': Essa solução '''não''' sobrevive a uma atualização do conjunto de ferramentas do systemd e também abre o acesso a qualquer endereço IP, o que não é recomendado.
:::*Modifique o arquivo systemd-logind.service padrão diretamente
:::<pre>sudo nano /lib/systemd/system/systemd-logind.service</pre>
:::*Comente a linha IPAddressDeny=any no arquivo
:::<pre>#IPAddressDeny=any</pre>
::*Reinicie o computador para que as configurações da tela de login sejam efetuadas.
:::<pre>sudo reboot</pre>
:Essa versão do Ubuntu (18.04.1 LTS) conta com uma visão experimental do GNOME Files, isso pode gera um problema para clicar e arrastar arquivos e pasta. Para resolver esse problema basta digita a linha abaixo no terminal:
::<pre>gsettings set org.gnome.nautilus.preferences use-experimental-views false</pre>

==O que fazer quando não consigo me logar?==

#Vá para o modo texto (Ctrl+Alt+F2).
#Logue-se como root.
#Execute os seguintes comandos:
##(Somente sistemas [http://pt.wikipedia.org/wiki/Ubuntu Ubuntu]):
##::Reinicie o cliente ypbind
##:::<pre>sudo ypbind restart</pre>
#Volte ao modo gráfico (Ctrl+Alt+F7).

==O que fazer quando meu home não é encontrado?==

#Vá para o modo texto (Ctrl+Alt+F2).
#Logue-se como root.
#Execute os seguintes comandos:
#:<pre>sudo mount -a&#10;sudo cd ~seu_usuario</pre>
#Se os seus arquivos apareceram, volte ao modo gráfico (Ctrl+Alt+F7) e logue-se normalmente. 
#Se os arquivos não apareceram, peça para alguém com a senha de root do servidor rodar o seguinte comando no servidor Gauss:
#:<pre>sudo exportfs -ra</pre>
#Tente montar novamente o home (volte ao passo ''3'').

==Como configurar a impressora?==

Siga as [[Utiliza%C3%A7%C3%A3o_das_Impressoras | instruções]] disponibilizadas pelo Instituto de Informática.

==Como habilitar acesso USB(Pen drives), floppy, cdrom, no Ubuntu com NIS?==

#Adicione no arquivo '''/etc/pam.d/common-account''' <pre>auth    optional        pam_group.so </pre>
#Adicione no arquivo '''/etc/security/group.conf''' <pre> *;*;*;Al0000-2400;audio,floppy,video,cdrom,plugdev,admin </pre>
Estas alterações irão fazer com que o serviço PAM adicione os grupos '''audio,floppy,video,cdrom,plugdev,admin''' localmente a todos os usuários com uid entre '''0000-2400''', independente da forma de autenticação (NIS, no nosso caso)

==Como instalar o Java da Oracle no Ubuntu?==
:A instalação do Oracle Java resume-se a adicionar um repositório que inclui o pacote java e depois instalar o pacote com o JDK7.
#Adicionando o repositório 
#:*Abra o terminal e escreva o seguinte comando para adicionar o repositório e atualizar os pacotes do Ubuntu:
#::<pre>sudo add-apt-repository ppa:webupd8team/java && sudo apt-get update</pre>
#Instalando os pacotes
#:Execute o seguinte comando para instalar o JDK7
#::<pre>sudo apt-get install oracle-java8-installer</pre>
#Verificando a Instalação
#:Caso não tenha ocorrido nenhum erro a instalação pode ser verificada com o comando:
#::<pre>java -version</pre>
#:Uma saída semelhante a está deve ocorrer:
#::<pre>java version "1.8.0_45"&#10;Java(TM) SE Runtime Environment (build 1.8.0_45-b14)&#10;Java HotSpot(TM) 64-Bit Server VM (build 25.45-b02, mixed mode)</pre>
