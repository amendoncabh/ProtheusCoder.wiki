Facilitador genérico de atualização para cadastros.
Parâmetros:
    cAlias -> Alias da tabela a ser processada.
    cExpApFim -> Expressão a ser apresentado ao final da atualização. Deve conter somente campos da tabela envolvida. Ex: 'B1_COD+" - "+B1_DESC'
    cCampos -> Campos permitidos para alteração separados por "/".
    aTxtApre -> Texto de apresentação inicial do assistente da rotina. Deve ser no formato de array. Ex: aTxtApre := {​"Linha 1","Linha 2","Linha 3","Linha 4"}​
    cPosiciona -> Função de posicione que pode ser passada para apresentação da mensagem de conclusão.
Exemplos:
    MATA984("SBM","BM_GRUPO+'-'+BM_DESC")
    MATA984("P37","P37_REPRES+'-'P37_GRUPO")