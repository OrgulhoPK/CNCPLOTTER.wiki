# Passos para montagem de uma CNC-Plotter


Esta máquina CNC é alimentada por dois motores de passo e um motor servo. Ou seja, ela atua ao longo dos eixos X, Y e Z. Além disso, todos esses motores são ativados usando o driver de motor L293D e a placa Arduino UNO. Se quisermos desenhar um caractere com esta máquina CNC, é necessário obter seu código G. O software Inkscape foi usado para isso. 
Além disso, o programa Arduino configura a máquina CNC para funcionar, e um programa de processamento é usado para executar o código G. Neste tutorial, descrevemos passo a passo como fazer tudo isso, e ao final do tutorial, você poderá criar facilmente uma máquina CNC em casa.

---
## Lista de Materiais Necessários

### Componentes Eletrônicos
1. **Arduino UNO**
   - **Descrição:** Controlador principal para receber e processar os comandos do arquivo G-code.
   - **Quantidade:** 1 unidade

2. **Placa driver de motor L293D (Motor Shield)**
   - **Descrição:** Permite o controle dos motores de passo, para mover os eixos X e Y.
   - **Quantidade:** 1 unidade

3. **Servo motor**
   - **Descrição:** [Descrição do servo motor]
   - **Quantidade:** 1 unidade

### Componentes de Movimento
4. **Gravador CD/DVD**
   - **Descrição:** [Descrição do gravador CD/DVD]
   - **Quantidade:** 2 unidades

5. **Mola**
   - **Tipo:** Serve no parafuso M4x35mm
   - **Quantidade:** 20 unidades

### Materiais de Conexão
6. **Fio de Cobre**
   - **Tipo:** Flexível, 0.75mm
   - **Quantidade:** 2 metros

### Fixadores
7. **Parafusos**
   - **Tipo:** M4x35mm
   - **Quantidade:** 10 unidades

8. **Porcas para parafuso**
   - **Tipo:** M4x35mm
   - **Quantidade:** 40 unidades

9. **Arruelas para parafuso**
   - **Tipo:** M4x35mm
   - **Quantidade:** 40 unidades

### Outros
10. **Caneta**
    - **Tipo:** Comum, esferográfica
    - **Quantidade:** 1 unidade

11. **Placa Metálica 5x5cm**
    - **Quantidade:** 1 unidade

12. **Placa de Espuma ou Metálica 10x5cm**
    - **Quantidade:** 1 unidade

### Nota
Todos os softwares e códigos estão disponíveis no repositório deste GitHub.

---

## Montagem da CNC

Para a realização da montagem, vale lembrar que TODOS os materiais citados acima serão utilizados para a montagem física da CNC, com exceção dos materiais usados no eixo Z (Placa 10x5cm, caneta), que dependendo da ocasião, poderão ser substituídos de acordo com a disponibilidade dos mesmos.

## Montagem da CNC

Para a realização da montagem, vale lembrar que TODOS os materiais citados acima serão utilizados para a montagem física da CNC, com exceção dos materiais usados no eixo Z (Placa 10x5cm, caneta), que dependendo da ocasião, poderão ser substituídos de acordo com a disponibilidade dos mesmos.

### Passo 1: Separar os Componentes dos Drivers de CD/DVD
A montagem começa abrindo e separando os componentes dos drivers de CD/DVD.

<img src="https://github.com/OrgulhoPK/CNCPLOTTER/blob/main/Images_wiki/Driver%20CD-DVD%20desmontado.jpeg" alt="Driver CD/DVD desmontado" width="500">

### Passo 2: Montar a Estrutura
A estrutura pode ser montada do jeito que preferir. Neste caso, foi mais viável reutilizar a carcaça dos drivers.
- Obtenha as medidas da parte de trás para furar e use essas medidas para furar a outra carcaça na horizontal.
- **Nota:** Analise se a parte de trás de alguma das duas carcaças é fechada. Caso nenhuma tenha uma parte metálica fechada, faça os furos na parte lateral.

<img src="https://github.com/OrgulhoPK/CNCPLOTTER/blob/main/Images_wiki/Medidas%20para%20furos%20da%20parte%20horizontal_.jpg" alt="Medidas para furos da parte horizontal" width="500">

### Passo 3: Fazer os Furos nas Carcaças
Para furar a segunda carcaça, utilize como base o furo da primeira, marcando onde estão os furos.

<img src="https://github.com/OrgulhoPK/CNCPLOTTER/blob/main/Images_wiki/Montagem%20inicial%20do%20case.jpg" alt="Montagem inicial do case" width="500">

### Passo 4: Juntar as Carcaças
Junte as duas carcaças e utilize dois parafusos, duas porcas e quatro ruelas para fixação do case.

  <tr>
    <td><img src="https://github.com/OrgulhoPK/CNCPLOTTER/blob/main/Images_wiki/Montagem%20do%20case%20inicial%20com%20tampa%20frontal.jpg" alt="Montagem inicial do case com tampa frontal" width="27.95%"></td>
    <td><img src="https://github.com/OrgulhoPK/CNCPLOTTER/blob/main/Images_wiki/Montagem%20inicial%20do%20case%20sem%20tampa%20frontal.jpg" alt="Montagem inicial do case sem tampa frontal" width="30%"></td>
  </tr>

### Passo 5: Preparar os Eixos X e Y
Para a montagem dos eixos X e Y, prepare a peça com o motor de passo, removendo cabos conectados e motores adicionais.

<img src="https://github.com/OrgulhoPK/CNCPLOTTER/blob/main/Images_wiki/Eixo%20X-Y.jpeg" alt="Eixo X-Y removido do driver CD/DVD" width="500">

### Passo 6: Testar os Motores de Passo
Depois da remoção, teste o motor de passo do eixo para entender suas conexões. Eles possuem 4 pinos (2 bobinas). Para isso, use um multímetro ou um LED simples.

<img src="https://github.com/OrgulhoPK/CNCPLOTTER/blob/main/Images_wiki/Teste%20motor%20de%20passo%204%20pinos%20no%20mult%C3%ADmetro.jpg" alt="Teste de continuidade no multímetro" width="500">

### Passo 7: Soldar os Fios nos Motores de Passo
Assim que testado e identificadas as bobinas, solde os fios nas bobinas, de maneira que fique fácil notar quais fios são de cada bobina.

<img src="https://github.com/OrgulhoPK/CNCPLOTTER/blob/main/Images_wiki/Solda%20dos%204%20pinos%20do%20motor%20de%20passo.jpg" alt="Solda dos 4 pinos do motor de passo" width="500">

### Passo 8: Instalar os Eixos no Case
Coloque os eixos já soldados no case montado, nivelando com as porcas e ruelas.

<img src="https://github.com/OrgulhoPK/CNCPLOTTER/blob/main/Images_wiki/Estrutura%20montada%20com%20os%20eixos%20XY.jpeg" alt="Estrutura montada com os eixos XY" width="500">

### Passo 9: Montar o Eixo Z

A montagem do eixo Z pode variar dependendo das preferências pessoais e das necessidades específicas do projeto. Abaixo, são fornecidas algumas abordagens comuns para a montagem do eixo Z:

1. **Montagem com Fusos de Rosca:** Este método envolve a utilização de fusos de rosca para movimentar a plataforma verticalmente. É uma opção popular devido à sua precisão e estabilidade.

   - *Imagem:* [Exemplo de montagem com fusos de rosca](link_da_imagem)
   - *Vídeo Tutorial:* [Montagem do eixo Z com fusos de rosca](link_do_vídeo)

2. **Montagem com Hastes Roscadas:** Nesta abordagem, hastes roscadas são usadas para permitir o movimento vertical da plataforma. É uma opção mais simples em comparação com os fusos de rosca, mas pode oferecer menos precisão em alguns casos.

   - *Imagem:* [Exemplo de montagem com hastes roscadas](link_da_imagem)
   - *Vídeo Tutorial:* [Montagem do eixo Z com hastes roscadas](link_do_vídeo)

3. **Montagem com Polias e Correias:** Alguns projetos utilizam polias e correias para criar o movimento vertical da plataforma. Esta abordagem pode oferecer uma operação suave e silenciosa.

   - *Imagem:* [Exemplo de montagem com polias e correias](link_da_imagem)
   - *Vídeo Tutorial:* [Montagem do eixo Z com polias e correias](link_do_vídeo)

É importante escolher o método de montagem que melhor atenda às suas necessidades de projeto e recursos disponíveis. Para obter mais detalhes sobre cada método, consulte as imagens fornecidas e os vídeos tutoriais vinculados.

