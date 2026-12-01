# Ransom-Keylogger_DIO
Aprendizados sobre o último módulo referente à captura de dados e malware do bootcamp de cyber da DIO

> Projeto de conclusão do bootcamp de Cibersegurança da DIO. Este README resume os conceitos estudados e as medidas de defesa relacionadas a ameaças que podem comprometer dados e dispositivos.

## Sobre o projeto

Durante o conteúdo, foram apresentados conceitos de ransomware, keyloggers, captura não autorizada de informações e riscos associados a aplicativos maliciosos. Também foram discutidas boas práticas para reduzir a exposição e responder com mais segurança a incidentes.

A linguagem Python foi citada como uma das tecnologias que podem ser usadas em demonstrações educacionais de segurança. O foco deste projeto é compreender os riscos e as defesas, sem criar ou executar malware.

## Objetivos de aprendizagem

- Entender, em nível conceitual, como ransomware pode afetar a disponibilidade de arquivos.
- Reconhecer o risco de keyloggers para a privacidade e a confidencialidade de informações.
- Compreender que dados capturados sem autorização podem ser enviados para fora do dispositivo, inclusive por canais comuns de comunicação.
- Identificar por que aplicativos com aparência legítima podem esconder comportamento malicioso.
- Relacionar os conceitos estudados a medidas preventivas, de detecção e de recuperação.
- Refletir sobre o uso responsável do conhecimento em cibersegurança.

## Conceitos estudados

### Ransomware e impacto nos arquivos

Ransomware é uma categoria de software malicioso que pode impedir o acesso a arquivos ou sistemas. Um método associado a essa ameaça é a criptografia não autorizada de dados, que pode tornar documentos indisponíveis e interromper atividades. Em incidentes reais, também pode haver tentativa de extorsão.

Criptografia, por si só, é uma tecnologia legítima usada para proteger informações. O risco descrito aqui está no uso malicioso que altera ou bloqueia arquivos sem autorização. Ter cópias de segurança atualizadas e testadas ajuda a recuperar dados, embora não elimine todos os impactos de um incidente.

### Keyloggers e captura de informações

Um keylogger é um tipo de software ou recurso malicioso projetado para registrar teclas digitadas sem o conhecimento ou consentimento da pessoa. Dependendo do contexto, as informações expostas podem incluir mensagens, consultas, dados pessoais ou credenciais digitadas.

A captura silenciosa é especialmente preocupante porque pode ocorrer sem sinais claros para a pessoa usuária. Informações obtidas dessa forma podem ser transmitidas a terceiros por diferentes canais, inclusive e-mail. Esse fluxo é tratado aqui somente como um risco de segurança: não foram desenvolvidos nem executados mecanismos de captura ou envio.

### Aplicativos disfarçados

Um aplicativo malicioso pode se apresentar como um arquivo ou programa esperado para levar alguém a abri-lo. Essa aparência não prova que o conteúdo é seguro. A origem do arquivo, a reputação do fornecedor, as permissões solicitadas e os avisos das ferramentas de segurança são sinais que devem ser avaliados antes de instalar ou executar um aplicativo.

### Python no contexto educacional

Python foi mencionado como uma linguagem utilizada em atividades e demonstrações de segurança. Como qualquer linguagem de programação, pode ser aplicada de forma legítima ou abusiva. Neste projeto, a referência a Python serve apenas para contextualizar o conteúdo do curso; não há código, instruções de execução ou implementação de malware.

## Boas práticas de defesa

- Mantenha o sistema operacional, aplicativos e ferramentas de segurança atualizados.
- Instale programas somente de fontes oficiais ou confiáveis e confira cuidadosamente a origem dos arquivos recebidos.
- Desconfie de anexos, links e pedidos inesperados, mesmo quando parecem vir de uma pessoa ou organização conhecida.
- Use senhas fortes e exclusivas; ative autenticação em dois fatores quando disponível.
- Conceda a aplicativos apenas as permissões necessárias e remova programas que não são mais usados.
- Mantenha cópias de segurança regulares, protegidas contra alterações indevidas, e verifique se a restauração funciona.
- Use uma conta sem privilégios administrativos para tarefas comuns, quando essa opção estiver disponível.
- Observe alertas do sistema e da ferramenta de segurança; diante de comportamento suspeito, procure suporte técnico responsável.
- Em uma organização, siga o processo interno de resposta a incidentes e comunique rapidamente a equipe responsável.

## Resultados e aprendizados

**Tipo de resultado:** aprendizado conceitual e revisão de práticas de defesa.

Com base no resumo do conteúdo fornecido para este projeto, os principais aprendizados foram:

- compreender a diferença entre proteger arquivos com criptografia e ter arquivos alterados maliciosamente;
- reconhecer o impacto potencial de ransomware na disponibilidade dos dados;
- identificar como keyloggers podem ameaçar a privacidade e a confidencialidade;
- perceber que a aparência legítima de um aplicativo não garante sua segurança;
- relacionar prevenção, cópias de segurança e atenção a sinais de risco com a redução de danos.

Não foram fornecidos resultados de testes, métricas, execução de amostras ou evidências de ataques. Portanto, este README não afirma que qualquer ataque tenha sido realizado. Complete a seção abaixo somente com informações verificáveis do seu projeto.


## Escopo ético e legal

Este material tem finalidade educacional e defensiva. O conteúdo é conceitual e não inclui código, instruções de implantação, ocultação, persistência, captura de credenciais ou envio de dados. Qualquer atividade prática de segurança deve ocorrer apenas em ambiente autorizado, com consentimento explícito e respeitando as regras do curso, da instituição e da legislação aplicável. Não tente testar esses conceitos em dispositivos, contas, redes ou dados de outras pessoas.

