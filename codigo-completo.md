#include <stdio.h>

int main(){
    
    int rotor_1[26], rotor_2[26], rotor_3[26]; //cada variavel representa um dos tres rotores de uma maquina de turing
    char char_; //a variavel char_ salva cada uma das variaveis da entrada e a passa pelos rotores conforme a codificacao
    int envia_1, envia_2, envia_3, vai_1=0, vai_2=0;
    
    for(int i=0; i<26; ++i){
        scanf("%d", &rotor_1[i]);
    }
    for(int i=0; i<26; ++i){
        scanf("%d", &rotor_2[i]);
    }
    for(int i=0; i<26; ++i){
        scanf("%d", &rotor_3[i]);
    }
    
    //122 e 97 representam os valores dos caracteres analisados na tabela ASCII
    while(scanf("%c", &char_)!=EOF){
        if((char_>='A' && char_<='Z') || (char_>='a' && char_<='z')){
            if(char_<=122 && char_>=97){
                char_=char_-97;
                envia_1=char_;
                envia_2=rotor_1[envia_1];
                envia_3=rotor_2[envia_2];
                char_=rotor_3[envia_3]+97;
            }
            else if(char_<=90 && char_>=65){
                char_=char_-65;
                envia_1=char_;
                envia_2=rotor_1[envia_1];
                envia_3=rotor_2[envia_2];
                char_=rotor_3[envia_3]+65;
            }
            printf("%c", char_);
            int primeiro=rotor_1[0];
            for(int rota_1=0; rota_1<26; rota_1++){
                if(rota_1!=25){
                    rotor_1[rota_1]=rotor_1[rota_1+1];
                }else{
                    rotor_1[25]=primeiro;
                }
            }
            vai_1++;
            if(vai_1%26==0){
                int segundo=rotor_2[0];
                for(int rota_2=0; rota_2<26; rota_2++){
                    if(rota_2!=25){
                        rotor_2[rota_2]=rotor_2[rota_2+1];
                    }else{
                        rotor_2[25]=segundo;
                    }
                }
                vai_2++;
            }
            if(vai_2%26==0 && vai_2!=0){
                int terceiro=rotor_3[0];
                for(int rota_3=0; rota_3<26; rota_3++){
                    if(rota_3!=25){
                        rotor_3[rota_3]=rotor_3[rota_3+1];
                    }else{
                        rotor_3[25]=terceiro;
                    }
                }
                vai_2=0;
                vai_1=0;
            }
        }else{
            //apos o caracter passar por todas as etapas de codificacao ele é devolvido ao usuario
            printf("%c", char_);
        }
    }
    return 0;
}
