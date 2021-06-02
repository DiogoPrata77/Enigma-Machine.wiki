Welcome to the Enigma-Machine wiki!
<p align="center">
 <a href="#Descrição">Descrição</a> • 
 <a href="#objetivo">Objetivo</a> •
 <a href="#Timeline">Timeline</a> • 
 <a href="#Estado de Desenvolvimento">Estado de Desenvolvimento</a> • 
 <a href="#Interação de Componentes">Interação de Componentes</a> • 
 <a href="#autor">Autor</a>
</p>
<h2 align="left" > 
	Descrição
</h2>

O objetivo deste projeto é implementar um sistema capaz de emular o comportamento de uma máquina Enigma, utilizando módulos separados. 
Enigma é uma máquina de cifra simétrica de componentes mecânicas e elétricas. Um utilizador ajusta os rotores para a posição inicial correta (chave simétrica) antes de registar uma mensagem no teclado. Cada tecla premida faz acender uma lâmpada da permutação pseudoaleatória resultante (caractere cifrado).

O código está organizado por diretorias, para cada componente (Arduino, Android e Raspberry Pi).

<h2 align="left" > 
	Objetivos
</h2>

Como principais objetivos tivemos :
- Um caractere não pode ser permutado de forma a alimentar o circuito de sua própria lâmpada (ou seja, pressionar um caractere sempre acenderá um caractere diferente)
- Pressionar a mesma tecla do mesmo caractere acenderá lâmpadas diferentes
- Em 1s o caracter pressionado deve acender a luz do codificado 
- Em 2s a mensagem deve ser recebida pelo Smartphone
- Em 1s reação das mudanças do rotor através de interfaces físicas
- Em 1s novos rotores podem ser usados

## Timeline
[[https://github.com/DiogoPrata77/Enigma-Machine/blob/main/image/186564240_183373273679560_2341676533739590118_n.jpg]]

## Estado de Desenvolvimento
O trabalho encontra-se totalmente desenvolvido, e alcançou os objetivos tidos em conta dentro do prazo proposto.

# State Machines 

## Arduino State Machine
<img src="https://github.com/DiogoPrata77/Enigma-Machine/blob/main/image/arduino.png" width=50% height=50%>


## Raspberry Pi State Machine

<img src="https://github.com/DiogoPrata77/Enigma-Machine/blob/main/image/194297779_287068039763286_782003126400313180_n.jpg" width=50% height=50%>




Existem 4 tipos diferentes de inputs que o User pode dar, levando estes a diferentes estados das maquinas.
Estes estados são compostos por : 
Markup : 
* Pressionar uma tecla fazendo o rotor se mover e atualizando o LCD
* Pressionar o botão do pin pad fazendo uma atualização no LCD, depois disso o usuário tem 3 segundos para pressionar a mesma tecla e avançar no alfabeto
* Pressionar a tecla Backspace , que fara com que o caracter anterior seja excluído
* Pressionar a tecla Enter sendo a mensagem enviada para o Raspberry

## Protocolo comunicação entre Arduino-Raspberry Pi
### Arduino -> RbPi
"0,PPP-WWW" corresponde à sequência de bytes com a informação de posição de cada um dos 3 rotores (P é uma letra alfabética de A-Z) e o wiring (W é um inteiro de 0-7).

"1,<msg>" corresponde ao envio da mensagem em claro para o RbPi. A mensagem termina com \n caractere limitador de nova linha.

### RbPi -> Arduino
"<msg>$" apenas a mensagem é enviada. De modo a determinar o fim da transmição da mensagem, o caractere $ é enviado.
$ é um caractere de controlo que permite facilitar a receção da mensagem programaticamente.

# Demo
https://github.com/DiogoPrata77/Enigma-Machine/blob/main/image/demo.webm

## Autores - Grupo 7 
André Oliveira 202004061 \
Ana Moreira 201704728 \
Diogo Prata 201604036 \
João Pereira 202004097
