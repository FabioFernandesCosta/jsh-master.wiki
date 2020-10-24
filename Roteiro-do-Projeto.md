<!-- Copy and paste the converted output. -->

<p>
<p style="text-align: right">
<strong>jsh – Interface de Linha de Comando </strong></p>
</p>
<p>
<p style="text-align: right">
<strong>Proj1 </strong></p>
</p>
<p>
    <strong>1 Introdução </strong>
</p>
<p>
    Neste trabalho, implementaremos uma Interface de Linha de Comando (CLI) em
Java, nos moldes do <em>bash</em>, <em>tcsh</em>, <em>fish</em>, <em>zsh</em>,
<em>cmd.exe</em>, <em>PowerShell</em>, dentre tantos outros. Obviamente a nossa
versão será mais simples, porém completamente funcional para atividades básicas
como: verificar o relógio; manipular e navegar pelo sistema de arquivos; lançar
novos processos rodando outros programas.
</p>
<p>
    O objetivo deste trabalho é nos aproximarmos das interfaces de programação
(APIs) mais baixas de um sistema operacional, que são as <strong>chamadas de
sistema</strong>. Especificamente, vamos conhecer as principais chamadas
oferecidas pela <em>Java Virtual Machine (JVM)</em>, que possuem a vantagem de
serem traduzidas para o sistema operacional hospedeiro sem precisarmos
reprogramar ou recompilar o programa, enquanto provêm funcionalidade similar.
</p>
<p>
    Este é um trabalho de caráter investigativo que contempla conteúdo
extra-aula, o que significa que vocês deverão pesquisar, procurando livros,
artigos e documentos da internet. Significa também que quem deixar para a última
hora não terá tempo hábil para fazê-lo.
</p>
<p>
    <strong>2 Ferramentas e Instruções </strong>
</p>
<p>
    A avaliação do projeto será feita por inspeção do código-fonte por mim, e
apresentação gravada em vídeo de até 5 minutos, em que o aluno deverá mostrar as
funcionalidades do programa implementado, rodando-o a partir de um terminal com
o seguinte comando: java -jar jsh.
</p>
<p>
    <strong>3 Bibliografia </strong>
</p>
<p>
    Para este trabalho, recomenda-se a utilização das seguintes fontes para
pesquisa e aprendizado dos tópicos pertinentes:
</p>
<p>
        1. ORACLE. Lesson: Basic I/O. The Java™Tutorial > Essential Classes.
Disponível em: <https://docs.oracle.com/javase/tutorial/essential/io/>.
</p>
<p>
        2. ORACLE. ProcessBuilder (Java SE 11 & JDK 11). Disponível em:
<https://docs.
oracle.com/en/java/javase/11/docs/api/java.base/java/lang/ProcessBuilder. html>.
</p>
<p>
        3. TANENBAUM, Andrew S. Sistemas operacionais modernos. Rio de Janeiro:
Prentice-Hall, 2010. 672 p. ISBN 9788576052371.
</p>
<p>
    <strong>Os dois primeiros itens são de leitura obrigatória</strong>. O
primeiro trata da manipulação de arquivos e diretórios, enquanto o segundo
aborda o lançamento de novos processos de programas terceiros.
</p>
<p>
    <strong>4 Roteiro de Atividades </strong>
</p>
<p>
    Este roteiro de trabalho inclui o pacote jsh.zip, que possui os arquivos de
código-fonte básicos do <em>jsh</em>, nosso shell. Estes arquivos têm algumas
funcionalidades e estrutura do programa pré-desenvolvidas. O que cada aluno
deverá fazer é incrementá-los de acordo com o roteiro de atividades que se
inicia a seguir:
</p>
<p>
        1. (1 ponto) Implemente o método exibirPrompt(), que escreve o prompt de
linha de comando do shell, que indica qual o usuário está utilizando e qual o
diretório de trabalho atual. O prompt do nosso shell é da forma
“login#UID:workdir>”. Como exemplo, se tivermos um usuário cujo <em>UID </em>é
1337, <em>nome de login </em>é “alunos2012”, e o <em>diretório atual de
trabalho<sup>1</sup></em> do processo do shell é “/home/shared/”, o prompt será
da seguinte forma:
</p>
<p>
        alunos2012#1337:/home/shared/%
</p>
<p>
        2. (1 ponto) O método lerComando() é responsável por ler o comando
digitado pelo usuário e criar uma instância da classe ComandoPrompt, que será
utilizada adiante pelo programa do shell para interpretar e executar o comando.
As especificações deste método e do construtor de ComandoPrompt encontram-se
como <em>javadocs </em>no código-fonte. Leia-as e implemente-as.
</p>
<p>
        3. (2 pontos) O método executarComando() recebe o comando lido e seus
parâmetros para realizar uma ação, desde que o comando seja entendido e
suportado. A lista de comandos suportados é a seguinte:
</p>
<p>
        (a) encerrar: termina o programa retornando 0 (significa que terminou
com sucesso, sem erros);
</p>
<p>
        (b) relógio: exibe a data e a hora atual do sistema. Implementar esta
ação no método exibirRelogio();
</p>
<p>
        (c) la: lista os nomes de todos os arquivos e diretórios do atual
diretório de trabalho, um em cada linha. Implementar esta ação no método
escreverListaArquivos(). (d) cd: cria um novo diretório com nome definido pelo
primeiro argumento em ComandoPrompt::getArgumentos. Este diretório é colocado no
diretório atual de trabalho. Implementar esta ação no método criarNovoDiretorio;
</p>
<p>
        (e) ad: apaga o diretório especificado pelo primeiro argumento em
ComandoPrompt::getArgumentos. Implementar esta ação no método apagarDiretorio;
</p>
<p>
        (f) mdt: troca o atual diretório de trabalho pelo especificado pelo
primeiro argumento em ComandoPrompt::getArgumentos. Implementar esta ação no
método mudarDiretorioTrabalho();
</p>
<p>
        4. (2 pontos) O nosso shell deve ser capaz de executar comandos de
terceiros, ou seja, outros programas instalados no computador. Essa
funcionalidade é cumprida pelo método executarPrograma(), que é chamada por
executarComando() caso o comando não seja nenhum dos pré-definidos pela questão
3. Para ficar mais claro, siga a sequência:
</p>
<p>
    <sup>1<em>Current working directory</em></sup>.
</p>
<p>
        1. executarComando() recebe o comando e argumentos digitados pelo
usuário;
</p>
<p>
        2. executarComando() verifica se o comando digitado se refere a alguma
das funcionalidades embutidas no shell, implementadas na questão 3;
</p>
<p>
        3. Se comando não for nenhum dos embutidos, executarComando() repassa o
comando e argumentos para executarPrograma();
</p>
<p>
        4. executarPrograma() obtém uma lista com todos os arquivos do diretório
de trabalho atual e verifica se algum deles tem o mesmo nome do comando. Se não
houver, o shell indica que o comando ou programa não existe e abre o prompt para
o usuário;
</p>
<p>
        5. Se houver um arquivo com o mesmo nome de comando, executarPrograma
verifica se esse arquivo tem permissão de execução. Se não houver, o terminal
indica que o arquivo não tem permissão para execução;
</p>
<p>
        6. Se o arquivo tiver permissão, executarPrograma() cria um novo
processo, que inicia execução enquanto o processo do shell espera por seu
término para prosseguir para o próximo comando.
</p>
<p>
        7. Quando o processo lançado se encerrar, o shell volta ao prompt,
lançando uma mensagem indicando erro na execução do processo filho caso seu
valor de retorno seja diferente de 0.
</p>
<p>
    <strong>5 Exemplo de uso do <em>jsh </em></strong>
</p>
<p>
    A seguir, a transcrição de um exemplo de uso de um jsh totalmente
implementado e funcional, em um sistema com as seguintes características:
</p>
<p>
    • Nome de login do usuário: professor
</p>
<p>
    • PID deste usuário: 1001
</p>
<p>
    • Data e hora do uso: 20/05/2014, às 14:45
</p>
<p>
    • Atual diretório de trabalho: /home/professor/
</p>
<p>
    • Arquivos deste diretório:
</p>
<p>
        <strong>– </strong>hobbit.txt
</p>
<p>
        <strong>– </strong>gabaritos.txt
</p>
<p>
        <strong>– </strong>Documentos
</p>
<p>
        <strong>– </strong>mesg_do_dia
</p>
<p>
        <strong>– </strong>mesg_do_dia.c
</p>
<p>
        <strong>– </strong>falha_arbitraria
</p>
<p>
        <strong>– </strong>falha_arbitraria.c
</p>
<p>
    <sup>2</sup>Ver classe ProcessBuilder do Java.
</p>

<p style="text-align: right">
• mesg_do_dia é um programa que escreve “The only way around is through.” e retorna 0 </p>
        • falha_arbitraria é um programa que escreve “Invalid arguments. Please, RTFM.” e retorna 1 (erro!) 

    Transcrição do uso: 
        professor#1001:/home/professor/% relogio 
        Sao 14:45 de 20/05/2014. 
        professor#1001:/home/professor/% la 
        Documentos 
        falha_arbitraria 
        falha_arbitraria.c 
        gabaritos.txt 
        hobbit.txt 
        mesg_do_dia 
        mesg_do_dia.c 
        professor#1001:/home/professor/% cd Musicas 
        professor#1001:/home/professor/% cd Sandbox 
        professor#1001:/home/professor/% ad Musicas 
        professor#1001:/home/professor/% la 
        Documentos 
        falha_arbitraria 
        falha_arbitraria.c 
        gabaritos.txt 
        hobbit.txt 
        mesg_do_dia 
        mesg_do_dia.c 
        Sandbox 
        professor#1001:/home/professor/% mdt Sandbox 
        professor#1001:/home/professor/% la 
        professor#1001:/home/professor/Sandbox/% mdt /home/professor professor#1001:/home/professor/% teste 
        Comando ou programa ’teste’ inexistente. 
        professor#1001:/home/professor/% hobbit.txt 
        Arquivo ’hobbit.txt’ não tem permissão para execução. 
        professor#1001:/home/professor/% mesg_do_dia 
        The only way around is through. 
        professor#1001:/home/professor/% falha_arbitraria 
        Invalid arguments. Please, RTFM. 
        ERRO: o programa indicou termino com falha! 
        professor#1001:/home/professor/% encerrar

    **5.1 mesg_do_dia e falha_arbitraria **
    Ambos programas são escritos em linguagem C. O código de mesg_do_dia.c é: 
    #include &lt;stdio.h> 
    int main() { 
printf("The only way around is through.\n"); 
    return 0; 
    } 

    O código de falha_arbitraria.c é: 

    #include &lt;stdio.h> 
    int main() { 
printf("Invalid arguments. Please, RTFM.\n");
    return 1; 
    } 

    Para compilar ambos, é necessário ter instalado no computador um compilador C (gcc ou clang, como sugestão) e executar os comandos 
        gcc -o mesg_do_dia mesg_do_dia.c 
        gcc -o falha_arbitraria falha_arbitraria.c 

    ou 

        clang -o mesg_do_dia mesg_do_dia.c 
        clang -o falha_arbitraria falha_arbitraria.c
