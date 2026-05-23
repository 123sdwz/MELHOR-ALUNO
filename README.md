algoritmo "MELHOR ALUNO"
var
   nota,maiorNota,piorNota,media,somaNotas:real
   qnt_alu,cont:inteiro
   nome,melhorAluno,piorAluno:caractere
inicio
      escreval("----------------------------")
      escreval("      ESCOLA MUNICIPAL      ")
      escreval("----------------------------")
      escreva ("QUANTOS ALUNOS A TURMA TEM?: ")
      leia    (qnt_alu)
      cont<-1
      piorNota<-11
      somaNotas <- 0
      enquanto (cont<=qnt_alu) faca
           escreval("ALUNO" ,cont)
           escreva("NOME DO ALUNO:")
           leia   (nome)
           escreva("NOTA DO ALUNO:")
           leia   (nota)
           se (nota>maiorNota)  entao
              maiorNota<-nota
              melhorAluno <- nome
            fimse
            
            somaNotas <-somaNotas + nota

            se (nota<piorNota)  entao
               piornota<-nota
              piorAluno<-nome
            fimse
            
            se (qnt_alu>0 ) entao
                media <-somaNotas / qnt_alu
            fimse


          cont<-cont +1
      fimenquanto
      escreval("--------------------------------------------------------------")
      escrevaL("O melhor aproveitamento foi de:",melhorAluno ," com a nota: ",maiorNota)
      escrevaL("E o pior aproveitamento foi de:",piorAluno, " com a nota: ",piorNota)
      escreval( "E a media da turma e:" ,media)
      escreval("--------------------------------------------------------------")
fimalgoritmo
