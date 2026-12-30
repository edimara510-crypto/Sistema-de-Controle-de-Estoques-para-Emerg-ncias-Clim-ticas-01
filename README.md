#include <stdio.h>   //Inclui funções padrão de entrada e saída (printf, scanf, fopen, fprintf, fgets)//
#include <stdlib.h>  //Inclui funções para alocação dinâmica de memória (malloc, free) e controle//
#include <string.h>  //Inclui funções para manipulação de strings (strcspn)//

//Enumeração (enum) para classificar a criticidade de cada suprimento no abrigo//
typedef enum {
    ESTOQUE_ADEQUADO = 1, //Quantidade suficiente para atender a demanda prevista da emergência//
    ESTOQUE_ALERTA,       //Quantidade abaixo da margem de segurança (necessita reposição breve)//
    ESTOQUE_CRITICO       //Ruptura iminente de estoque (prioridade máxima de compra/doação)//
} NivelCriticidade;

//Estrutura (struct) para armazenar os dados de cada item de emergência//
typedef struct {
    int codigo;                  //Código identificador único do suprimento//
    char nome[40];               //Nome do item (ex: Agua Potavel, Cesta Basica, Cobertor)//
    int quantidade_atual;        //Quantidade física disponível no galpão no momento//
    int consumo_diario_estimado; //Consumo médio diário esperado durante o evento climático//
    int dias_autonomia;          //Quantos dias o estoque atual suporta sem reposição//
    NivelCriticidade status;     //Estado de alerta calculado para o item (usando o enum)//
} Suprimento;

//Protótipo da função original que calcula a autonomia e atualiza o status por referência//
void avaliarSuprimento(Suprimento *item, int *total_criticos);

//Protótipo da função que grava o inventário em arquivo texto e lê de volta na tela//
void salvarELerInventario(Suprimento *lista, int qtd_itens, int total_criticos);

int main() { //Função principal onde inicia a execução do programa//
    int qtd_itens;          //Armazena quantos tipos diferentes de suprimentos serão cadastrados//
    int total_criticos = 0; //Contador de itens que atingiram estado crítico (passado por referência)//
    int i;                  //Variável de controle para os laços de repetição (for)//

    //Exibe o cabeçalho do sistema no console//
    printf("===================================================================\n");
    printf("   SISTEMA DE CONTROLE DE ESTOQUES PARA EMERGENCIAS CLIMATICAS     \n");
    printf("===================================================================\n\n");

    //Solicita ao operador a quantidade de itens a gerenciar//
    printf("Quantos tipos de suprimentos deseja cadastrar no abrigo? ");
    scanf("%d", &qtd_itens); //Lê o número inteiro digitado pelo usuário//
    getchar();               //Limpa o caractere '\n' (Enter) deixado no buffer pelo scanf//

    //Valida se a quantidade informada é positiva//
    if (qtd_itens <= 0) {
        printf("\nErro: A quantidade de suprimentos deve ser maior que zero.\n");
        return 1; //Encerra o programa indicando código de erro 1//
    }

    //Uso de memória alocada dinamicamente. A função malloc() reserva na memória Heap um bloco contínuo com tamanho exato para armazenar 'qtd_itens' estruturas do tipo Suprimento durante a execução//
    Suprimento *estoque = (Suprimento *) malloc(qtd_itens * sizeof(Suprimento));

    //Verifica se o sistema operacional conseguiu alocar a memória solicitada//
    if (estoque == NULL) {
        printf("\nErro critico: Memoria insuficiente para alocar o inventario.\n");
        return 1; //Encerra o programa caso o ponteiro retorne nulo//
    }

    //Laço de repetição para cadastrar cada suprimento no vetor dinâmico//
    for (i = 0; i < qtd_itens; i++) {
        estoque[i].codigo = 100 + i; //Gera um código automático sequencial (100, 101, 102...)//

        printf("\n--- Cadastro do Suprimento #%d (Codigo %d) ---\n", i + 1, estoque[i].codigo);

        printf("Nome do item (ex: Agua 5L, Colchao, Kit Higiene): ");
        fgets(estoque[i].nome, sizeof(estoque[i].nome), stdin); //Lê o nome com espaços com segurança//
        estoque[i].nome[strcspn(estoque[i].nome, "\n")] = 0;    //Remove a quebra de linha ('\n') ao final//

        printf("Quantidade atual em estoque (unidades): ");
        scanf("%d", &estoque[i].quantidade_atual); //Lê a quantidade física disponível//

        printf("Consumo diario estimado na emergencia (unidades/dia): ");
        scanf("%d", &estoque[i].consumo_diario_estimado); //Lê a demanda diária esperada//
        getchar(); //Limpa o buffer do teclado para a próxima leitura de texto com fgets//

        //Chamada de função original com passagem de parâmetros por referência. Enviamos os endereços de memória (&) da struct atual e do contador 'total_criticos' para que a função altere os valores originais diretamente na memória//
        avaliarSuprimento(&estoque[i], &total_criticos);
    }

    //Grava o boletim de estoque em arquivo texto e exibe seu conteúdo lido do disco//
    salvarELerInventario(estoque, qtd_itens, total_criticos);

    //Libera a memória alocada dinamicamente pelo malloc() para evitar vazamento de memória//
    free(estoque);
    estoque = NULL; //Boa prática: aponta o ponteiro para NULL após liberar o espaço//

    return 0; //Finaliza o programa com sucesso (código 0)//
}

    //Implementação da função original com passagem por referência (ponteiros *). Calcula quantos dias o estoque dura e atualiza o status do item e o contador global de alertas.//
    void avaliarSuprimento(Suprimento *item, int *total_criticos) {
    //Evita divisão por zero caso o consumo diário informado seja menor ou igual a zero//
    if (item->consumo_diario_estimado <= 0) {
        item->dias_autonomia = 999; //Define autonomia máxima simbólica quando não há consumo//
    } else {
        //Calcula a autonomia inteira em dias dividindo o estoque pelo consumo diário//
        //O operador seta (->) acessa os campos da struct através do ponteiro 'item'//
        item->dias_autonomia = item->quantidade_atual / item->consumo_diario_estimado;
    }

    //Classifica o nível de criticidade com base na autonomia em dias//
    if (item->dias_autonomia <= 2) {
        item->status = ESTOQUE_CRITICO; //2 dias ou menos: risco imediato de desabastecimento//
        (*total_criticos)++;            //Incrementa o valor original da variável apontada por total_criticos//
    } else if (item->dias_autonomia <= 5) {
        item->status = ESTOQUE_ALERTA;  //Entre 3 e 5 dias: exige solicitação de reposição//
    } else {
        item->status = ESTOQUE_ADEQUADO; //Mais de 5 dias: estoque resiliente para a crise//
    }
}

    //Escrita e leitura de arquivo texto (.txt). Salva os dados processados em 'inventario_emergencia.txt' e depois lê o arquivo para exibição//
    void salvarELerInventario(Suprimento *lista, int qtd_itens, int total_criticos) {
    FILE *arquivo;   //Declara um ponteiro para estrutura FILE de controle de arquivo//
    int i;           //Variável contadora para percorrer a lista//
    char linha[160]; //Buffer de caracteres para armazenar cada linha lida do arquivo//

    // 1. ESCRITA NO ARQUIVO: Abre/cria o arquivo no modo "w" (write / escrita)//
    arquivo = fopen("inventario_emergencia.txt", "w");
    if (arquivo == NULL) { //Verifica se ocorreu falha na criação/abertura do arquivo//
        printf("\nErro ao criar o arquivo de inventario!\n");
        return; //Interrompe a função caso não consiga abrir o arquivo//
    }

    //Grava o cabeçalho do relatório dentro do arquivo texto//
    fprintf(arquivo, "=========================================================================\n");
    fprintf(arquivo, "BOLETIM LOGISTICO DE ESTOQUE - DEFESA CIVIL / ABRIGO CLIMATICO\n");
    fprintf(arquivo, "=========================================================================\n");
    fprintf(arquivo, "COD | ITEM                 | QTD   | CONSUMO/DIA | AUTONOMIA | STATUS\n");
    fprintf(arquivo, "-------------------------------------------------------------------------\n");

    //Percorre todos os itens cadastrados e escreve cada registro formatado no arquivo//
    for (i = 0; i < qtd_itens; i++) {
        fprintf(arquivo, "%3d | %-20s | %5d | %11d | %4d dias | ",
                lista[i].codigo,
                lista[i].nome,
                lista[i].quantidade_atual,
                lista[i].consumo_diario_estimado,
                lista[i].dias_autonomia);

        //Converte o valor da enumeração (enum) em texto descritivo no arquivo//
        if (lista[i].status == ESTOQUE_ADEQUADO) {
            fprintf(arquivo, "ADEQUADO\n");
        } else if (lista[i].status == ESTOQUE_ALERTA) {
            fprintf(arquivo, "ALERTA\n");
        } else {
            fprintf(arquivo, "CRITICO\n");
        }
    }

    fprintf(arquivo, "-------------------------------------------------------------------------\n");
    fprintf(arquivo, "RESUMO: %d item(ns) em estado CRITICO necessitando reposicao imediata.\n", total_criticos);

    fclose(arquivo); //Fecha o arquivo para salvar os dados definitivamente no disco//

    // 2. LEITURA DO ARQUIVO: Reabre o mesmo arquivo agora no modo "r" (read / leitura)//
    arquivo = fopen("inventario_emergencia.txt", "r");
    if (arquivo == NULL) { //Verifica se o arquivo pode ser aberto para leitura//
        printf("\nErro ao ler o arquivo de inventario!\n");
        return; //Retorna caso haja erro de leitura//
    }

    printf("\n\n=== CONTEUDO LIDO DO ARQUIVO 'inventario_emergencia.txt' ===\n\n");

    //Lê o arquivo linha por linha até atingir o final (EOF / NULL) e imprime no terminal//
    while (fgets(linha, sizeof(linha), arquivo) != NULL) {
        printf("%s", linha); //Exibe no console a linha lida do arquivo texto//
    }

    fclose(arquivo); //Fecha o arquivo após concluir a leitura//
}
