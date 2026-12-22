# Educa Avalia

## Executar localmente

1. Instale o Node.js 22 ou 24 com npm.
2. Extraia o ZIP em uma pasta e abra o terminal onde está o arquivo `package.json`.
3. Execute `npm run dev`. Na primeira vez, o npm baixa as dependências automaticamente. É preciso ter internet nessa etapa.
4. Abra o endereço Local exibido no terminal, normalmente http://localhost:5173. Para encerrar o servidor, pressione Ctrl+C.

Use `npm test` para os testes de calendário e `npm run build` para gerar a versão estática em `dist`.

## Firebase

O aplicativo usa o projeto original `educa-avalia-bf151` e as coleções do Firestore em `artifacts/educa-avalia-default/public/data`. O acesso exige internet. O login do administrador `gabriell` continua usando a senha anterior. Os demais usuários entram com as credenciais dos cadastros existentes. Ao entrar, a aplicação lê os dados do projeto. Operações de criação, edição e exclusão feitas pelo usuário afetam o banco real. Nenhum cadastro é criado automaticamente na instalação.

Caso sua instalação original use outro identificador de caminho, defina `VITE_FIREBASE_APP_ID_PATH` em `.env.local` antes de iniciar o Vite. Esse identificador é o segmento após `artifacts/`, diferente do appId do SDK.

Os rascunhos do planejamento continuam no navegador. O aplicativo não importa os registros fictícios antigos do navegador para o Firestore. Se a rede falhar, confirme que suas alterações foram salvas antes de fechar a página. Não há fila persistente para entregas não confirmadas.

## Segurança

A integração preserva o esquema original, com sessão anônima no Firebase Auth, credenciais de cadastro no Firestore e identificação do administrador no aplicativo. A interface não consegue impor permissões no servidor. As regras do projeto continuam sendo a barreira de acesso. Oculte o acesso público e revise as regras antes de disponibilizar o sistema a terceiros. Para proteger dados escolares, migre as credenciais antigas para contas individuais no Firebase Authentication e valide papéis e matrículas nas regras do Firestore. Não inclua chaves de contas de serviço no navegador.

## Planejamento

Cada horário gera uma linha. Os cinco modelos em planos.json preservam o calendário e os conteúdos da planilha enviada. Alterar o período ou a semana desliga as exceções originais. Em Feriados e reposições, marque novamente a opção para usá-las ou informe o total de horários de cada dia especial. Zero exclui o dia. O sistema não consulta calendários externos.

Para repetir parte do plano, selecione a primeira aula em Conteúdos e habilidades. Períodos curtos usam apenas a parte da sequência que couber. Períodos maiores recebem sugestões de aprofundamento. Em outras disciplinas, o gerador usa temas digitados, títulos de atividades e provas no período ou o nome do componente, nessa ordem. Revise as sugestões antes de usar. A coluna de acompanhamento é reservada para preenchimento manual.

Os rascunhos ficam no navegador por usuário e opção selecionada. A opção de turma livre guarda um único rascunho. As alterações manuais de aulas são ligadas à data e ao número do horário. Baixe o Excel para guardar uma cópia independente. O arquivo modelo.xlsx define as colunas, a identidade da escola e os estilos da exportação.

## Gerar plano completo

No menu Planos de aula, escolha a turma, informe o período e ajuste a grade semanal. Clique em **Gerar plano completo** e depois em **Baixar Excel**. A prévia se atualiza se você alterar a grade. As aulas editadas manualmente continuam vinculadas à data e ao horário. Para desfazer uma alteração, abra a aula e clique em Desfazer edição.

O modo automático sugere habilidades, tarefas, critérios de avaliação e materiais. Usa primeiro os temas informados, depois os títulos de atividades e provas da turma no período. Sem esses dados, há sequências de Manutenção de Computadores, Desenvolvimento Web, Análise de Projetos de Sistemas, Laboratório de Software e Matemática do 9º ano. As demais disciplinas recebem um roteiro geral. Inclua a ementa com um tema por linha para personalizar. Se o período for curto, a prévia informa quantos temas ficaram de fora. Havendo horários suficientes, o plano inclui diagnóstico, projeto, avaliação e recuperação.

**Gerar várias abas** monta planos automáticos para as turmas marcadas, cada uma com seu calendário. Confira o período de cada turma antes de baixar. Essa exportação mantém os rascunhos originais. O gerador funciona localmente, sem chave de API ou consulta automática à BNCC. Revise a proposta conforme o currículo e o calendário da escola.
