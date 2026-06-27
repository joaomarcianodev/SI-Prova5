# SI-Prova5

Implemente, em um ambiente virtualizado, um cenário de ataque Man-in-the-Middle (MITM) com foco em técnicas como ARP Spoofing ou DNS Spoofing. A atividade deve incluir a configuração de pelo menos duas máquinas virtuais (uma vítima e uma atacante), demonstrando a interceptação e análise de tráfego entre os dispositivos, utilizando ferramentas como Ettercap, Bettercap ou Wireshark para evidenciar o funcionamento do ataque.

O ambiente deve ser totalmente controlado e isolado, garantindo a segurança e a ética da atividade. O aluno deverá registrar o processo completo, incluindo a preparação do ambiente, execução do ataque e apresentação das evidências coletadas.

# Apresentação

[Link da Apresentação](https://youtu.be/8dFKrS_hzh4)

# Definindo IPs

## Maquina 1 (servidor) - Metasploitable: 
sudo ifconfig eth0 192.168.1.10 netmask 255.255.255.0 up

## Máquina 2 (atacante) - Kali:
sudo ifconfig eth0 192.168.1.11 netmask 255.255.255.0 up

## Máquina 3 (vítima) - Windows:
192.168.1.12/24

# Ataque
(com todas as máquinas ligadas) <br>
(Dentro do Kali - Máquina 2) <br>
sudo wireshark <br>
(placa padrão - eth0) <br>
(aplicar filtro http) <br>
 <br>
(em outro terminal no Kali) <br>
(iniciar servidor para captura) <br>
sudo ettercap -T -q -M arp:remote /192.168.1.12// /192.168.1.10// <br>
 <br>
(no windows - Máquina 3) <br>
(abrir navegador) <br>
http://192.168.1.10 <br>
(acessar Mutillidae ou DVWA) <br>
(enviar login falso)

# Captura
(voltar para o Kali) <br>
(ver captura no wireshark)

# Sobre o comando ettercap

> ettercap: É a chamada do programa em si que estamos utilizando para fazer a interceptação.

> -T (Text interface): Diz ao Ettercap para rodar em modo Texto (diretamente no terminal). Se você não colocar o -T, ele tentará abrir aquela interface gráfica com botões e menus que mencionamos na nossa conversa anterior.

> -q (Quiet): Significa modo Silencioso. O Ettercap costuma exibir na tela absolutamente todos os pacotes de rede que ele vê passando. O -q serve para limpar a poluição visual, fazendo com que ele só imprima na sua tela mensagens realmente importantes (como senhas interceptadas em texto claro).

> -M (Man-in-the-Middle): Este parâmetro informa ao programa qual é a categoria de ataque que você quer executar.

> arp:remote: É o complemento do -M. Ele diz qual é a técnica específica de MITM que você escolheu. Neste caso, estamos dizendo para ele usar a falsificação de endereços locais (arp) para interceptar conexões remotas (remote), ou seja, a comunicação entre o Windows e o Servidor, mas que estão no mesmo ambiente (a sua Rede Interna virtualizada).

> /IP_DO_WINDOWS// e /IP_DO_METASPLOITABLE//: Esta é a sintaxe de Alvos (Targets) do Ettercap. O padrão da ferramenta para definir um alvo é escrevê-lo entre barras, no formato MAC/IP/IPv6/PORTA. Como no nosso laboratório nós não precisávamos especificar uma porta exata ou o endereço MAC, nós apenas colocamos o endereço IP e deixamos o restante vazio (por isso o IP fica entre uma barra no início e duas barras no final //). O primeiro conjunto é o Target 1 (a vítima) e o segundo é o Target 2 (o servidor).
