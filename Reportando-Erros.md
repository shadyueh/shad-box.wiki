# Orientações para registro de erros
O registro de issues deverá seguir a seguinte lista
1. Título
2. Descrição
3. Passos para Reprodução
4. Resultados Esperados
5. Resultados Encontrados
6. Funcionalidade (opcional)
7. Tipo
8. Navegador
9. Dispositivo móvel
10. S.O. (sistema operacional)
11. Anexos (arquivos de evidências em vídeo ou imagem) – O campo Anexos deve conter arquivos de vídeo ou conjunto de screenshots contendo todas as ações realizadas para a reprodução da falha, desde a página inicial da aplicação testada até a ocorrência do bug.

## Título
O título deve ser capaz de dar uma ideia concisa e clara da ocorrência encontrada. O título da ocorrência deve permitir que outros testadores identifiquem se a ocorrência encontrada já foi registrada (evitando, assim, ocorrências duplicadas).

## Descrição
A descrição deve conter uma explicação detalhada da ocorrência encontrada.

## Passos para Reprodução
Os passos para reprodução devem ser bem detalhados e sem ambiguidades e redundância. Não assuma que determinados passos são óbvios e serão entendidos pelo revisor. Caso existam pré-condições para a reprodução da ocorrência, as mesmas devem ser detalhadas. Este campo deve ser utilizado para convencer de que a ocorrência existe e é reproduzível.

Coloque cada passo separado por marcadores. É mais simples de entender os passos quando estão com marcadores do que apenas texto.

* Acessar a “Tela de Cadastro de Usuários”;
* Não informar os campos obrigatórios;
* Clicar em [Salvar];

É melhor que…

“_Acesse a tela de cadastro de usuário sem informar os campos obrigatórios e clique em salvar._”

Vale ressaltar que o vídeo com a evidência do problema não substitui a descrição do passo-a-passo do problema.

## Resultados Encontrados
Descrição do que o sistema está entregando após a execução dos passos.

## Resultados Esperados
Descrição do que é esperado após a execução dos passos e uma comparação com o que é atualmente exibido pelo sistema que difere do resultado esperado.

## Tipo
Associar o tipo da ocorrência encontrada de forma correta e que caracterize realmente o tipo da ocorrência. A seguir são descritos cada tipo de ocorrência:

1. Falhas Impeditivas: impedem o uso de alguma funcionalidade do software. Não existem saídas ou alternativas para contorná-las.
2. Falhas Funcionais: produzem um comportamento ilógico ou inesperado da aplicação onde o resultado obtido é diferente do esperado. A diferença entre uma falha funcional e uma falha impeditiva é que as falhas funcionais podem ser contornadas.
3. Falhas de Texto – Qualquer ocorrência relacionada ao uso incorreto de algum idioma.
4. Falhas de Interface (GUI): são aquelas relacionadas à interface gráfica, à apresentação do software, exceto as falhas de texto. Exemplos: componentes desalinhados, renderização incorreta de interface, cores inconsistentes com guia de estilos, etc.
5. Melhorias: não são propriamente falhas, mas sim sugestões para o aprimoramento do software. As sugestões são dadas com base na experiência do USUÁRIO e nos padrões de mercado.
6. Segurança: são falhas que possibilitam acessar o sistema sem fazer uso de autenticação devida, sendo possível acessar funcionalidades, coletar dados, modificar dados, modificar o comportamento da aplicação ou interromper o funcionamento da aplicação.
Vale ressaltar que nem todos os tipos de ocorrências estarão presentes em todos os projetos. Por exemplo, pode ocorrer de em um projeto só poderem ser registradas ocorrências funcionais.

## Navegador
Informar os navegadores nos quais a ocorrência aconteceu.

## Dispositivo (Opcional)
Informar o dispositivo móvel no qual a ocorrência aconteceu.

## S.O.
Informar o Sistema Operacional no qual a ocorrência aconteceu.

## Anexos
Os anexos podem receber qualquer tipo de arquivo, mas o principal uso deles é para evidenciar a ocorrência. As evidências das ocorrências são obrigatórias para todos os tipos.

Para evidenciar, podem ser anexados screenshots ou vídeos. Utilize arquivos com os seguintes formatos: MP4, AVI, WMV, PNG, JPG e GIF.

Podem ser utilizados serviços de hospedagem de vídeos na Internet, caso o limite de upload não seja suficiente.

Vale ressaltar que a inclusão de anexos não elimina a necessidade de preencher os demais campos com o detalhamento esperado.