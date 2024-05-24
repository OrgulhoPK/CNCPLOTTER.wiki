# Passos para montagem de uma CNC-Plotter


Esta máquina CNC é alimentada por dois motores de passo e um motor servo. Ou seja, ela atua ao longo dos eixos X, Y e Z. Além disso, todos esses motores são ativados usando o driver de motor L293D e a placa Arduino UNO. Se quisermos desenhar um caractere com esta máquina CNC, é necessário obter seu código G. O software Inkscape foi usado para isso. 
Além disso, o programa Arduino configura a máquina CNC para funcionar, e um programa de processamento é usado para executar o código G. Neste tutorial, descrevemos passo a passo como fazer tudo isso, e ao final do tutorial, você poderá criar facilmente uma máquina CNC em casa.

---
## Lista de Materiais Necessários

| Nº | Nome | Quantidade |
| --- | --- | --- |
| 1 | Arduino UNO | 01 Un. |
| 2 | Driver de motor L293D (Motor Shield) | 01 Un. |
| 3 | Servo motor | 01 Un. |
| 4 | Gravador CD/DVD | 02 Un. |
| 5 | Fio de Cobre Flexível, 0.75mm (metro) | 02 Un. |
| 6 | Parafusos M4x35mm | 10 Un. |
| 7 | Porcas para parafuso M4x35mm | 40 Un. |
| 8 | Molas que sirvam nos parafusos M4x35mm | 20 Un. |
| 9 | Arruelas para parafuso M4x35mm | 40 Un. |
| 10 | Caneta esferográfica | 01 Un. |
| 11 | Placa Metálica 5x5cm | 01 Un. |
| 12 | Placa de Espuma ou Metálica 10x5cm | 01 Un. |


> [!NOTE]
> Todos os softwares e códigos estão disponíveis no repositório deste [GitHub](https://github.com/OrgulhoPK/CNCPLOTTER).


---


## Montagem da CNC

Para a realização da montagem, vale lembrar que TODOS os materiais citados acima serão utilizados para a montagem física da CNC, com exceção dos materiais usados no eixo Z (Placa 10x5cm, caneta), que dependendo da ocasião, poderão ser substituídos de acordo com a disponibilidade dos mesmos.
 
 <details>

<summary> Passo 1 - Separar os componentes dos drivers de CD/DVD. </summary>

- A montagem começa abrindo e separando os componentes dos drivers de CD/DVD.

<img src="https://github.com/OrgulhoPK/CNCPLOTTER/blob/main/Images_wiki/Driver%20CD-DVD%20desmontado.jpeg" alt="Driver CD/DVD desmontado" width="500">
 
</details>

<details>

<summary>Passo 2 - Montar a Estrutura.</summary>

- A estrutura pode ser montada do jeito que preferir. Neste caso, foi mais viável reutilizar a carcaça dos drivers.

- Obtenha as medidas da parte de trás para furar e use essas medidas para furar a outra carcaça na horizontal.
> Nota: 
> Analise se a parte de trás de alguma das duas carcaças é fechada. Caso nenhuma tenha uma parte metálica fechada, faça os furos na parte lateral.

<img src="https://github.com/OrgulhoPK/CNCPLOTTER/blob/main/Images_wiki/Medidas%20para%20furos%20da%20parte%20horizontal_.jpg" alt="Medidas para furos da parte horizontal" width="500">
 
</details>

<details> 
<summary> Passo 3 - Fazer os Furos nas Carcaças. </summary> 

- Para furar a segunda carcaça, utilize como base o furo da primeira, marcando onde estão os furos.

<img src="https://github.com/OrgulhoPK/CNCPLOTTER/blob/main/Images_wiki/Montagem%20inicial%20do%20case.jpg" alt="Montagem inicial do case" width="500">

</details> 
 
<details> 

<summary> Passo 4 - Juntar as Carcaças. </summary> 

- Junte as duas carcaças e utilize dois parafusos, duas porcas e quatro ruelas para fixação do case.

  <tr>
    <td><img src="https://github.com/OrgulhoPK/CNCPLOTTER/blob/main/Images_wiki/Montagem%20do%20case%20inicial%20com%20tampa%20frontal.jpg" alt="Montagem inicial do case com tampa frontal" width="27.95%"></td>
    <td><img src="https://github.com/OrgulhoPK/CNCPLOTTER/blob/main/Images_wiki/Montagem%20inicial%20do%20case%20sem%20tampa%20frontal.jpg" alt="Montagem inicial do case sem tampa frontal" width="30%"></td>
  </tr>

</details> 
 
 <details> 

<summary> Passo 5 - Preparar os Eixos X e Y. </summary> 

- Para a montagem dos eixos X e Y, prepare a peça com o motor de passo, removendo cabos conectados e motores adicionais.

<img src="https://github.com/OrgulhoPK/CNCPLOTTER/blob/main/Images_wiki/Eixo%20X-Y.jpeg" alt="Eixo X-Y removido do driver CD/DVD" width="500">

</details>   
<details> 

<summary> Passo 6 - Testar os Motores de Passo. </summary> 

- Depois da remoção, teste o motor de passo do eixo para entender suas conexões. Eles possuem 4 pinos (2 bobinas). Para isso, use um multímetro ou um LED simples.

<img src="https://github.com/OrgulhoPK/CNCPLOTTER/blob/main/Images_wiki/Teste%20motor%20de%20passo%204%20pinos%20no%20mult%C3%ADmetro.jpg" alt="Teste de continuidade no multímetro" width="500">

</details> 
<details> 

<summary> Passo 7 - Soldar os Fios nos Motores de Passo. </summary> 

- Assim que testado e identificadas as bobinas, solde os fios nas bobinas, de maneira que fique fácil notar quais fios são de cada bobina.

<img src="https://github.com/OrgulhoPK/CNCPLOTTER/blob/main/Images_wiki/Solda%20dos%204%20pinos%20do%20motor%20de%20passo.jpg" alt="Solda dos 4 pinos do motor de passo" width="500">

</details> 
<details> 

<summary> Passo 8 - Instalar os Eixos no Case. </summary> 

- Coloque os eixos já soldados no case montado, nivelando com as porcas e ruelas.

<img src="https://github.com/OrgulhoPK/CNCPLOTTER/blob/main/Images_wiki/Estrutura%20montada%20com%20os%20eixos%20XY.jpeg" alt="Estrutura montada com os eixos XY" width="500">

</details> 
<details> 

<summary> Passo 9 - Montar o Eixo Z e a base do eixo Y. </summary> 

- A montagem do eixo Z pode variar dependendo das preferências pessoais e das necessidades específicas do projeto. Abaixo, são fornecidas algumas abordagens de outros tutoriais de CNC comuns para a montagem do eixo Z:

1. **Montagem padrão com base, caneta e servo motor** 

   - *Imagem:* [Exemplo 1 de montagem do eixo Z](https://github.com/OrgulhoPK/CNCPLOTTER/blob/main/Images_wiki/Modelo%201-EixoZ.jpeg)
   - *Vídeo Tutorial:* [How to make a DIY mini Arduino CNC drawing machine using two CD / DVD ROMs](https://www.youtube.com/watch?v=KsZn5lQo1DY&ab_channel=SriTuHobby)

2. **Montagem com partes do driver**

   - *Imagem:* [Exemplo 2 de montagem do eixo Z](https://github.com/OrgulhoPK/CNCPLOTTER/blob/main/Images_wiki/Modelo%202-EixoZ.jpeg)
   - *Vídeo Tutorial:* [How to make Mini CNC plotter machine at home using Arduino, L293d Motor shield & old DVD drive](https://www.youtube.com/watch?v=opZ9RgmOIpc&ab_channel=MrInnovative)

3. **Montagem com base acrílica**

   - *Imagem:* [Exemplo de montagem com polias e correias](https://github.com/OrgulhoPK/CNCPLOTTER/blob/main/Images_wiki/Modelo%203-EixoZ.jpeg)
   - *Vídeo Tutorial:* [Mini cnc arduino partes mecanicas](https://www.youtube.com/watch?v=B-9iX34_5gs&list=PLRCUGdiwjMbpPWgmiWWTU_iUyUwSsUdWU&index=2&ab_channel=proyectoF)

É importante escolher o método de montagem que melhor atenda às suas necessidades de projeto e recursos disponíveis. Para obter mais detalhes sobre cada método, consulte as imagens fornecidas e os vídeos tutoriais vinculados.

</details> 

---

## Instalação e configuração dos Drivers.

Programas necessários:

 - [Arduino IDE](https://www.arduino.cc/en/software) (Utilizado para programar o Arduino com o Motorshield)
 - [Inkscape 0.48](https://inkscape.org/release/inkscape-0.48/?latest=1) (Necessário para gerar o arquivo GCode, apartir de um PNG)
 - [Processing 3.5.4](https://processing.org/download/) (Necessário para enviar os comandos do GCode para o arduino configurado)


> [!NOTE]
> Nesta parte do tutorial, os passos estão acompanhados de um GIF, ilustrando como prosseguir.

Passos:

<details> 

<summary> Configurar o Arduino com o Motor-Shield. </summary> 





- Adicione as duas bibliotecas [Servo.h](https://github.com/arduino-libraries/Servo/archive/refs/heads/master.zip) e [AFMotor.h](https://github.com/adafruit/Adafruit-Motor-Shield-library/archive/refs/heads/master.zip), no programa do Arduino.
<img src="https://github.com/OrgulhoPK/CNCPLOTTER/assets/108903467/7b59296a-23a3-464a-b64f-489d075ba94a" alt="Adicionando bibliotecas no arduino" width="1000">

- O arquivo na pasta [CNC_code](https://github.com/OrgulhoPK/CNCPLOTTER/tree/main/CNC_code), está o código de pré configuração do arduino, com o motor-shield L293D. Abra o software do arduino, e faça upload para a placa.
<img src="https://github.com/OrgulhoPK/CNCPLOTTER/assets/108903467/6dbec1c8-1a4c-4c82-be4c-a5544cb9dd11" alt="Realizando o upload na placa Arduino" width="1000">









</details> 


2- Agora vamos configurar o software Inkscape. Para isso, baixe e instale este software através do link abaixo. Inkscape: https://inkscape.org/release/inkscape-0.48/?latest=1

3- Em seguida, inclua a extensão do código G no software. Para isso, use os arquivos da pasta "G-code extention" insira-o na pasta de extensão de instalação do software Inkscape. (slide 22)

4- Para vetorizar a imagem, e gerar o arquivo .gcode, siga o passo a passo dos slides 23 a 32.

5- Ok, vamos executar o arquivo de código G-code. Para isso, baixe e instale o Processing IDE. Processing IDE: https://processing.org/download/
