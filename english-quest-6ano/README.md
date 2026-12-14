# English Quest — The Championship | 6º ano

Registro de continuidade — 14/12/2026
Professor Jasson Bruno — Escola Delfina de Jesus Amorim

## Objetivo
Circuito individual e assíncrono de inglês para celular, exclusivamente para o sexto ano, sem salas ou equipes. Reaproveitar estruturas existentes testadas e aprovadas; não reconstruir os jogos do zero. Preservar as pastas originais 6ano-campeonato e 6ano-jogos-mobile.

## Conteúdo de referência
Plano de Curso LI 2026, páginas 5–7, somente sexto ano. Conteúdos previstos, sujeitos à confirmação de que foram efetivamente ministrados.
- 1º bimestre: importância do inglês, alphabet, introductions, greetings, expressions, short dialogues, verb to be afirmativo, Simple Present introdutório, imperative/classroom commands, personal pronouns, possessive adjectives.
- 2º: verb to be afirmativo, negativo e interrogativo, numbers, days of the week, months of the year, telling time, school objects and places, prepositions of place, classroom expressions.
- 3º: family members, genitive case ('s), parts of the house, there is/there are, plural of nouns, Present Continuous afirmativo.
- 4º: daily routine, action verbs, Simple Present (rotina), animals and pets, colors, music and preferences, revisão.

## Fases propostas
1. Vocabulary Adventure — associação inglês/português, 15 pares; banco de 120.
2. Hangman Challenge — palavras, alfabeto, números, dias, meses, família, animais e casa; 10 desafios, banco proposto 80.
3. Lucky Wheel — cumprimentos, comandos, expressões, números, horas, preposições e música; 10 desafios, banco proposto 90.
4. Million Challenge — pronomes, possessivos, to be, genitivo, plurais, there is/are, Simple Present e Present Continuous afirmativo; 10 desafios, banco proposto 100.
5. Traffic Light — identificar frases corretas/incorretas; gramática do sexto ano; 15 desafios, banco proposto 100.
6. Final Race — revisão geral contextualizada, diálogos curtos e compreensão auditiva quando possível; 15 desafios, banco proposto 110.
Total proposto: 75 desafios, banco de 600, máximo base de 1500 XP por fase/9000 no circuito. Dificuldade proposta: 50% fácil, 35% intermediária, 15% desafiadora; sorteio equilibrado, alternativas embaralhadas, sem ambiguidades, linguagem acessível, revisão de gabaritos.

## Requisitos
- Mobile first, orientação vertical, ótimo aproveitamento da tela, botões confortáveis, texto legível, evitar rolagem durante desafios quando possível, respeitar áreas seguras, otimizar celulares simples, testar Android/iPhone.
- Cadastro individual, apelido, turma, avatar ou selfie opcional com autorização dos responsáveis; ranking restrito aos participantes autorizados; não publicar fotos de menores na internet aberta.
- Firebase: autenticação, persistência de progresso, ranking por fase e geral em tempo real, validação confiável das pontuações, regras de segurança e armazenamento protegido de fotos. Não confundir com Supabase utilizado no campeonato anterior.
- Treinamento ilimitado sem impacto no ranking oficial; competição com regras justas; não eliminar por desempenho ruim.
- Trilhas de aventura, avanço e vitória, efeitos sonoros, combos, medalhas, molduras, mensagens motivacionais bilíngues especialmente após derrotas parciais, controles de som e modo sensorial. Reaproveitar recursos existentes; músicas originais ou licenciadas.
- Painel do professor, exportação, acompanhamento por turma, possibilidade de retomar progresso; PWA proposta.

## Estado verificado
Repositório jassonbruno-tech/english-game-hub, branch main.
Arquivo criado: english-quest-6ano/vocabulary-match.html
Commit: 0ec4e1f688fc9fc9d9328696a89ea81f12e2faf6
Adaptado do arquivo 6ano-jogos-mobile/vocabulary-match.html. Mantém associação por pares e efeitos existentes (referências success.wav, combo.wav, error.wav, victory.wav). Banco de 120 pares únicos, 20 em cada um dos seis grupos: escola, família, casa, animais, cores/música, ações/rotina. Sorteio de 15, três pares simultâneos, 100 XP por acerto e desconto de 20 por tentativa incorreta (mínimo zero), recorde local. Sem salas/equipes, sem Supabase na nova versão. Os originais não foram modificados.
A versão é de treinamento local, não uma competição pronta. Não foi validada em navegador/celular real, nem confirmada publicação via GitHub Pages, nem verificado áudio em execução. Firebase, selfie, ranking, trilhas complementares e outras fases ainda não implementados.

## Próximo passo
Validar a primeira fase em celular e identificar configuração Firebase disponível. Criar estrutura central compartilhada de identificação, autenticação, progresso e ranking com segurança antes de adaptar as demais fases. Manter a pasta independente english-quest-6ano. Não alterar os jogos originais. As regras e quantidades propostas podem ser ajustadas pelo professor.
