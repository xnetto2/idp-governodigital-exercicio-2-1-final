# Relatório v2 - Mapa de atores da consulta processual pública no e-Proc/JMU

## 1. Escopo e método

Este relatório analisa a consulta processual pública relacionada ao e-Proc/JMU como uma jornada transversal de governo digital, e não como um único sistema isolado. O serviço envolve a Consulta Judicial Unificada da Justiça Militar da União, os ambientes do e-Proc de primeira e segunda instância, páginas institucionais de orientação, canais de atendimento e regras de publicidade ou restrição de dados processuais. As principais referências públicas consideradas são a Consulta Judicial Unificada da JMU (https://processos.stm.jus.br/), a página de sistemas indicada pelo Superior Tribunal Militar (https://www.stm.jus.br/institucional/corregedoria/sistemas), o portal institucional do STM/JMU (https://www.stm.jus.br/), o canal de Plantão Judiciário e Balcão Virtual (https://www.stm.jus.br/primeira-instancia/plantao-judiciario-e-balcao-virtual), o Conselho Nacional de Justiça (https://www.cnj.jus.br/) e o Ministério Público Militar (https://www.mpm.mp.br/).

A análise parte de fontes públicas e de inferência institucional. Portanto, há uma limitação metodológica: o relatório não substitui teste de usabilidade, auditoria técnica, análise de logs, entrevista com usuários ou validação formal junto aos órgãos responsáveis. Para uma versão conclusiva, seria necessário registrar data de acesso, telas observadas, filtros disponíveis, mensagens de erro, comportamento em dispositivos móveis, critérios de acessibilidade e diferenças reais entre consulta pública, área autenticada e sistemas internos.

## 2. Descrição sintética do serviço público

A consulta processual pública permite que cidadãos, partes, advogados, defensorias, órgãos públicos, pesquisadores, jornalistas e demais interessados localizem e acompanhem informações públicas sobre processos da Justiça Militar da União. O serviço atende a objetivos de transparência ativa, publicidade processual, controle social e redução da necessidade de atendimento presencial. Ao mesmo tempo, deve respeitar segredo de justiça, proteção de dados pessoais, segurança da informação e limites de acesso a documentos sensíveis.

O serviço não se resume à tela de busca. Ele depende de bases processuais, cadastros, documentos eletrônicos, regras de publicação, controle de sigilo, autenticação quando houver áreas restritas, suporte ao usuário, governança tecnológica e normas administrativas e judiciais.

## 3. Jornada do usuário

A jornada começa quando o usuário precisa confirmar a existência de um processo, acompanhar movimentações, verificar uma decisão, obter informação para defesa de direito ou pesquisar dados públicos. O primeiro ponto crítico é descobrir qual canal usar: Consulta Judicial Unificada, e-Proc de primeira instância, e-Proc de segunda instância, portal institucional, Balcão Virtual ou suporte do e-Proc. Essa fragmentação aumenta a chance de abandono, especialmente para usuários sem familiaridade jurídica.

Depois, o usuário informa número processual, dados de busca ou filtros disponíveis. Se encontra o processo, precisa interpretar classe, órgão julgador, partes, movimentações, datas e eventuais documentos públicos. Se não encontra, precisa verificar se digitou o número CNJ corretamente, se está na instância certa, se o processo tem restrição de publicidade ou se precisa de atendimento humano. A jornada ideal deveria explicar essas possibilidades em linguagem simples, sem exigir que o cidadão conheça previamente a arquitetura institucional da JMU.

## 4. Atores envolvidos

Os usuários externos incluem cidadão interessado, parte processual, advogados, Defensoria Pública da União, advocacia privada ou pública, pesquisadores, jornalistas, familiares de partes, entidades da sociedade civil e órgãos públicos que consultam informações para atuação institucional.

Os produtores e validadores de informação incluem servidores das Auditorias da JMU e do STM, magistrados da primeira instância, ministros do STM, membros do Ministério Público Militar, defensores, advogados, peritos, oficiais de justiça e demais participantes processuais cujos atos, manifestações ou registros alimentam o processo eletrônico.

Os atores institucionais de governança incluem Justiça Militar da União, Superior Tribunal Militar, Auditorias e Circunscrições Judiciárias Militares, Corregedoria, Ouvidoria, unidades de atendimento, área de tecnologia da informação, área de segurança da informação, encarregado de dados pessoais/LGPD, comitês ou grupos gestores do e-Proc quando existentes, Conselho Nacional de Justiça e órgãos de controle.

Os atores técnicos e operacionais incluem equipes responsáveis por infraestrutura, desenvolvimento, sustentação, monitoramento, autenticação, certificados digitais, banco de dados, backups, logs, disponibilidade, resposta a incidentes, acessibilidade e eventuais fornecedores ou parceiros tecnológicos.

## 5. Relações e responsabilidades

A relação central ocorre entre usuário externo e Administração Judiciária: o usuário busca informação compreensível, atualizada e acessível; a JMU e o STM devem oferecer informação pública correta, preservar sigilos legais e manter canais de suporte. Servidores registram e conferem atos; magistrados e ministros produzem decisões; Ministério Público, Defensoria, advogados e demais participantes inserem manifestações que movimentam os autos. A publicidade desses atos depende de regras processuais, administrativas e técnicas.

A área de TI não é apenas suporte invisível: ela viabiliza disponibilidade, integridade, controle de acesso, logs, interoperabilidade e segurança. A área de segurança da informação e o encarregado de dados devem ajudar a definir controles contra exposição indevida, coleta massiva, acesso não autorizado e retenção inadequada de dados. Ouvidoria, corregedoria, Balcão Virtual e suporte funcionam como canais de correção quando a consulta pública falha, quando há erro cadastral, indisponibilidade, dificuldade de acesso ou dúvida sobre restrição de documento.

## 6. Gargalos e riscos

Os principais gargalos são fragmentação dos canais, linguagem jurídica opaca, dependência do número processual correto, ausência de orientação clara sobre instância, dificuldade de distinguir ausência de resultado de restrição legítima, e falta de indicação simples sobre o próximo passo quando a busca falha.

Os riscos incluem exposição indevida de dados pessoais ou sensíveis, indexação por buscadores, raspagem massiva de dados, inconsistência entre bases de primeira e segunda instância, indisponibilidade, ataques de negação de serviço, falhas de autenticação, ausência de trilha de auditoria suficiente, excesso de logs com dados pessoais, barreiras para pessoas com deficiência, baixa usabilidade em celulares e interpretação equivocada de movimentações por usuários leigos. Também há risco institucional: se a consulta pública não for clara e confiável, aumenta a demanda por atendimento humano e diminui a confiança na transparência judicial.

## 7. Oportunidades de melhoria e indicadores

As melhorias prioritárias seriam criar uma entrada única com explicação objetiva dos canais, oferecer glossário jurídico contextual, indicar claramente primeira ou segunda instância, melhorar mensagens de erro, reforçar acessibilidade, publicar orientações sobre publicidade e sigilo, limitar coleta automatizada abusiva sem prejudicar transparência legítima e explicitar canais de recurso ou correção.

Indicadores úteis incluem taxa de sucesso da busca, tempo médio para localizar processo, percentual de buscas sem resultado, volume de chamados ao suporte por tipo de problema, disponibilidade do serviço, conformidade com critérios de acessibilidade, incidentes de privacidade, tempo de correção de erro cadastral e satisfação do usuário. Esses indicadores permitiriam transformar o mapa de atores em instrumento de gestão, e não apenas em descrição institucional.

## Incorporação normativa da auditoria v1

Em atendimento à auditoria v1, a versão v2 passa a conectar expressamente a jornada de consulta processual pública no e-Proc/JMU a marcos normativos concretos. A publicidade dos atos processuais deve ser compreendida à luz do art. 5º, LX, da Constituição Federal, segundo o qual a lei só pode restringir a publicidade dos atos processuais quando a defesa da intimidade ou o interesse social o exigirem. No plano infraconstitucional, o art. 189 do Código de Processo Civil estabelece hipóteses de segredo de justiça, indicando que a publicidade processual não é absoluta e deve ser modulada quando houver interesse público, proteção à intimidade ou dados sensíveis envolvidos.

A consulta processual pela internet também se relaciona diretamente com a Resolução CNJ nº 121/2010, que disciplina a divulgação de dados processuais eletrônicos na rede mundial de computadores e assegura o acesso a dados básicos dos processos judiciais pela internet. Essa norma ajuda a delimitar o que pode ser disponibilizado de forma pública e o que deve exigir cautela, autenticação ou restrição de acesso.

A Lei nº 12.527/2011, Lei de Acesso à Informação, reforça o dever de transparência ativa e passiva da Administração Pública, mas deve ser aplicada em conjunto com a Lei nº 13.709/2018, Lei Geral de Proteção de Dados Pessoais, que impõe princípios como finalidade, necessidade, adequação, segurança e prevenção no tratamento de dados pessoais. Assim, o serviço de consulta processual pública deve equilibrar transparência, publicidade dos atos processuais, proteção de dados pessoais, sigilo legal, segurança da informação e linguagem cidadã.


## Síntese final

A consulta processual pública no e-Proc/JMU é um serviço relevante de governo digital, mas sua efetividade depende da articulação entre atores jurídicos, administrativos, técnicos, regulatórios e usuários externos. A versão aprimorada do mapa mostra que o problema não é apenas disponibilizar uma busca online: é garantir uma jornada compreensível, segura, acessível, auditável e coerente entre canais. O serviço deve equilibrar publicidade processual, proteção de dados, segurança operacional e linguagem cidadã, com responsabilidades claras e métricas capazes de orientar melhoria contínua.
