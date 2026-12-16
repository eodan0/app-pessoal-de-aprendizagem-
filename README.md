# Trilha — um espaço de aprendizagem

Protótipo local de uma plataforma de aprendizagem personalizada para estudantes.

## Como usar

Abra `index.html` em um navegador. Na primeira visita, escolha seu ano escolar e
seu jeito preferido de aprender. As preferências, a sequência diária e o progresso
das missões ficam salvos no armazenamento local do navegador. Use as preferências
para escolher entre os visuais Clássico, Noturno, Gótico e Sky; a escolha também fica salva.
O botão de lua alterna rapidamente entre os modos claro e escuro.
O ícone de envelope abre um formulário de feedback; os comentários também ficam
somente neste navegador, sem envio a um servidor.

O protótipo inclui Português, Matemática, Ciências, Geografia, História, Inglês,
Artes e Educação Física. Em cada matéria, escolha um assunto e responda a um
desafio interativo. O conteúdo atual é demonstrativo, não um curso completo para
cada série: as trilhas agrupam anos em três faixas curriculares e reutilizam poucas
lições e questões de exemplo. Ainda faltam sequências anuais completas, conteúdos
e avaliações próprios por habilidade da BNCC, além de revisão pedagógica sistemática.
A professora coruja Olívia apresenta dicas breves que podem ser alternadas na tela inicial.

## Estrutura de uma aula

Cada missão segue uma sequência: foco da aula, prática relacionada ao assunto,
checkpoint com feedback explicativo e conclusão. O progresso é acompanhado por
assunto. Após uma conclusão correta, o app agenda uma revisão para o dia seguinte;
novas conclusões espaçam o retorno progressivamente, até 30 dias. Como o app é
local, o formulário de feedback salva os dados somente neste navegador.

## Referência curricular e limites

Os focos apresentados são uma orientação temática resumida baseada na BNCC, não
uma reprodução completa de livros, currículos estaduais ou todas as habilidades
anuais. A BNCC do Ensino Médio não fixa a mesma distribuição de cada habilidade
por 1º, 2º e 3º ano para todas as redes; por isso, essa etapa aparece como uma
sequência sugerida. Na BNCC do Ensino Fundamental, Língua Inglesa começa no 6º ano;
antes disso, a oferta depende da escola ou da rede.

Referência oficial: [Base Nacional Comum Curricular (MEC)](https://basenacionalcomum.mec.gov.br/images/BNCC_EI_EF_110518_versaofinal_site.pdf).

## Referências de design e ideias para próximas melhorias

O fluxo usa como inspiração as trilhas e checkpoints de domínio do
[Khan Academy](https://www.khanacademy.org/mastery) e as lições curtas e elementos
de progresso do [Duolingo](https://www.duolingo.com/efficacy), sem copiar sua
interface. Para as escolhas pedagógicas, consultei o guia do [Institute of
Education Sciences sobre estudo e aprendizagem](https://ies.ed.gov/ncee/wwc/PracticeGuide/1),
as [diretrizes UDL do CAST](https://udlguidelines.cast.org/) e o critério de
contraste mínimo da [WCAG 2.2](https://www.w3.org/WAI/WCAG22/Understanding/contrast-minimum.html).

- Adaptar os intervalos de revisão às respostas e à confiança do estudante.
- Criar uma aula e um conjunto de questões próprios para cada tópico e habilidade BNCC.
- Alternar explicações, exemplos resolvidos e perguntas de recuperação ativa.
- Combinar recursos visuais com explicações em texto e feedback que explique o erro.
- Incluir metas de aprendizagem curtas, acompanhamento de confiança e opção de
  revisar o progresso por assunto.
- Verificar contraste, navegação por teclado e legibilidade em todos os temas.

## Referências visuais

O tema Gótico agora usa silhuetas de arco ogival, molduras ornamentais discretas,
ameixa escura e detalhes de latão, inspirados em elementos da
[arquitetura gótica](https://www.britannica.com/art/Gothic-architecture).
Sky usa gradientes de horizonte, nuvens leves e superfícies translúcidas,
com inspiração em [fotografias de céus e nuvens](https://unsplash.com/s/photos/pastel-sky).
As formas e efeitos da interface são feitos em CSS; nenhuma imagem externa é copiada.

## Publicação e dados

O projeto é uma aplicação estática publicada no
[GitHub Pages](https://eodan0.github.io/app-pessoal-de-aprendizagem-/); atualizações
enviadas à branch `main` são implantadas pelo GitHub Actions. O progresso permanece
no mesmo navegador e na mesma origem por
meio do `localStorage`; não há conta, sincronização entre dispositivos ou migração
automática dos dados salvos em outro endereço. Feedbacks também ficam apenas no
dispositivo e navegador em que foram registrados.
