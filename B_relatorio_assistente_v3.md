# Relatório v3 - Mapa final de atores da consulta processual pública no e-Proc/JMU

## 1. Escopo, evidências e limites

Este relatório analisa a consulta processual pública relacionada ao e-Proc/JMU como uma jornada de governo digital composta por sistemas, páginas institucionais, bases processuais, canais de suporte e regras de publicidade ou restrição de dados. O objeto não é apenas uma tela de busca, mas o conjunto de interações que permite ao cidadão localizar, compreender e acompanhar informações públicas sobre processos da Justiça Militar da União.

As referências públicas consideradas incluem a Consulta Judicial Unificada da JMU (https://processos.stm.jus.br/), a página de sistemas do Superior Tribunal Militar (https://www.stm.jus.br/institucional/corregedoria/sistemas), o portal institucional do STM/JMU (https://www.stm.jus.br/), o Plantão Judiciário e Balcão Virtual (https://www.stm.jus.br/primeira-instancia/plantao-judiciario-e-balcao-virtual), o Conselho Nacional de Justiça (https://www.cnj.jus.br/), o Ministério Público Militar (https://www.mpm.mp.br/) e a Autoridade Nacional de Proteção de Dados (https://www.gov.br/anpd/pt-br). A análise usa essas fontes públicas e inferências institucionais. Pontos como arquitetura interna, logs, contratos, fluxos reais de resposta a incidentes e critérios internos de sigilo exigiriam validação formal com JMU/STM.

## 2. Serviço público analisado

A consulta processual pública no e-Proc/JMU viabiliza transparência judicial, controle social e acesso remoto a informações processuais. Cidadãos, partes, advogados, defensores, órgãos públicos, pesquisadores e jornalistas podem consultar dados como número processual, classe, órgão julgador, situação, movimentações, datas e documentos públicos quando disponíveis. O serviço deve equilibrar publicidade processual, segredo de justiça, Lei de Acesso à Informação, Lei Geral de Proteção de Dados, normas do CNJ, acessibilidade digital e segurança da informação.

## 3. Jornada detalhada do usuário

A jornada começa quando o usuário tem uma necessidade concreta: saber se existe processo, acompanhar andamento, verificar decisão, confirmar movimentação, pesquisar dado público ou buscar informação para defesa de direito. Em seguida, ele precisa descobrir o canal adequado. Essa etapa é crítica porque o usuário pode encontrar o portal institucional, a Consulta Judicial Unificada, o e-Proc de primeira instância, o e-Proc de segunda instância, o Balcão Virtual ou canais de suporte.

Depois, o usuário realiza a busca com número processual, nome ou filtros disponíveis. Se encontra resultado, interpreta dados jurídicos que podem ser difíceis para leigos: classe processual, distribuição, órgão julgador, movimentação, decisão, trânsito em julgado e restrição de documento. Se não encontra resultado, há várias hipóteses: erro no número CNJ, processo em outra instância, ausência de publicidade, segredo de justiça, falha de indexação, indisponibilidade temporária ou canal inadequado. A jornada termina bem quando o usuário entende o resultado e sabe o próximo passo. Termina mal quando recebe silêncio, erro genérico ou informação juridicamente correta, mas incompreensível.

## 4. Mapa conceitual textual dos atores

No centro está o cidadão ou usuário externo, que demanda informação pública compreensível, atualizada e acessível. Ao redor dele estão as partes processuais, advogados, Defensoria Pública, Ministério Público Militar, OAB, peritos, oficiais de justiça, testemunhas, vítimas, familiares, pesquisadores, imprensa e órgãos públicos interessados.

A JMU e o STM atuam como responsáveis institucionais pela prestação jurisdicional, pela governança do serviço e pela confiabilidade da informação publicada. As Auditorias e Circunscrições Judiciárias Militares produzem e mantêm registros da primeira instância; magistrados e ministros produzem decisões; servidores cadastram atos, atualizam movimentações, conferem informações e aplicam regras de tramitação.

Os sistemas e bases processuais conectam atos internos à consulta pública. A TI garante infraestrutura, disponibilidade, autenticação, banco de dados, backups, monitoramento, interoperabilidade, integridade e segurança. A segurança da informação e o encarregado de LGPD atuam sobre riscos de acesso indevido, excesso de exposição, logs, incidentes, anonimização e proteção de dados pessoais. CNJ, corregedorias, ouvidorias, órgãos de controle e ANPD influenciam normas, fiscalização, padrões de atendimento, transparência e proteção de direitos. Balcão Virtual, suporte e ouvidoria funcionam como canais de recuperação da jornada quando o autosserviço falha.

## 5. Relações, responsabilidades e tensões

A relação cidadão-JMU/STM exige que o serviço seja público, inteligível e confiável. A relação unidades judiciárias-servidores-sistemas exige que atos processuais sejam registrados corretamente, classificados quanto à publicidade e publicados de forma consistente. A relação agentes processuais-sistema ocorre quando advogados, defensores, Ministério Público, peritos e outros participantes geram peças e movimentações que podem se tornar visíveis ao público, conforme regras de sigilo.

A relação TI-LGPD-controle é decisiva: a TI não apenas mantém o sistema no ar; ela implementa controles que tornam possível cumprir publicidade sem expor dados indevidos. A LGPD e a segurança da informação tensionam o serviço: mais transparência pode ampliar controle social, mas também pode aumentar risco de exposição, raspagem massiva e reidentificação de pessoas vulneráveis. O suporte humano fecha o ciclo: quando a interface não resolve, Balcão Virtual, suporte e ouvidoria orientam, corrigem ou encaminham.

## 6. Riscos e fricções

As principais fricções são fragmentação de canais, linguagem jurídica opaca, dependência do número correto do processo, baixa clareza sobre instância, mensagens de erro pouco explicativas, dificuldade de distinguir “não encontrado” de “restrito” e ausência de orientação clara para o próximo passo.

Os riscos jurídicos incluem violação de segredo de justiça, exposição indevida de dados pessoais e tratamento incompatível com a LGPD. Os riscos técnicos incluem indisponibilidade, falhas de autenticação, inconsistência entre bases, ausência de auditoria suficiente, logs excessivos, ataques de negação de serviço e coleta automatizada abusiva. Os riscos operacionais incluem falta de dono institucional para melhorias, página de orientação desatualizada, baixa coordenação entre áreas e aumento de demanda no suporte. Os riscos de experiência do usuário incluem abandono, interpretação errada de movimentações e exclusão de pessoas com deficiência ou baixa familiaridade digital.

## 7. Oportunidades de melhoria priorizadas

A primeira melhoria é criar uma entrada única de orientação, com explicação simples sobre qual canal usar, diferença entre instâncias, hipóteses de não localização e contatos de suporte. A segunda é melhorar mensagens de erro e resultados vazios, indicando possíveis causas sem revelar dado sigiloso. A terceira é inserir glossário contextual para termos processuais. A quarta é realizar auditoria de acessibilidade e testes com usuários leigos, inclusive em celular e leitor de tela. A quinta é criar governança mínima de conteúdo, privacidade e indicadores.

Indicadores recomendados: taxa de sucesso de busca, percentual de buscas sem resultado, tempo médio para localizar processo, disponibilidade do serviço, chamados por tipo de problema, tempo de resposta do suporte, incidentes de privacidade, conformidade de acessibilidade, correções cadastrais e satisfação do usuário.

## Síntese final

A consulta processual pública no e-Proc/JMU é um serviço essencial de transparência judicial, mas sua qualidade depende da coordenação entre cidadão, JMU/STM, unidades judiciárias, servidores, agentes processuais, sistemas, TI, controle, LGPD e canais de suporte. A principal conclusão é que o serviço deve ser tratado como uma jornada integrada: informação correta, linguagem cidadã, segurança, proteção de dados, acessibilidade e atendimento humano precisam funcionar em conjunto. Sem essa coordenação, o sistema pode existir formalmente, mas continuar difícil, arriscado ou insuficiente para quem precisa exercer seu direito de acesso à informação judicial.


