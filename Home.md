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
No ambito da cadeira de Sistemas Distribuidos o nosso grupo decidiu escolher o trabalho Enigma Machine pois foi o que nos despertou um maior interresse.
O objetivo fundamental deste projeto é implementar um sistema capaz de emular o comportamento de uma máquina Enigma, utilizando módulos separados. Para esta implementação o software é organizado em quatro partes principais que são a interface do usuário no Arduino-Uno, o mecanismo criptográfico, o banco de dados e a interface do usuário no Android. ( explicado mais a frente de maneira aprofundada ) .
O Enigma é um dispositivo de codificação de fluxo elétrico e mecânico. Um usuário ajustaria os rotores para a posição inicial correta antes de digitar uma mensagem em uma máquina de escrever como um teclado. A configuração do rotor é a chave simétrica. Cada pressionamento de tecla acenderia uma lâmpada representando a permutação do caractere pressionado em seu caractere cifrado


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

## Interação de Componentes
