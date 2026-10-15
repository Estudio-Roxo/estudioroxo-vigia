# Vigia do site do Estúdio Roxo

A cada 15 minutos, o GitHub abre as páginas principais de estudioroxo.com.br (português, inglês e
espanhol, contato, cases e blog) e confere o certificado. Se alguma página falhar duas vezes seguidas,
ou se o certificado estiver a menos de 14 dias de vencer, a execução falha e o GitHub manda um e-mail
para o dono deste repositório.

Repositório público de propósito: o GitHub não cobra automação de repositório público, e aqui só há
endereços que já são públicos. Uma vez por mês o vigia grava `ultimo-ok.txt`, para o GitHub não
desligar o agendamento por falta de atividade.

Para testar na hora: aba Actions > vigia > Run workflow.
