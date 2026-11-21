# Permissões e privacidade

O que o app usa, quando e por quê. A política completa está em [Política de Privacidade](https://andrereal179.github.io/Prismo-Drive/privacidade.html).

## 🔒 O que o app usa e por quê

*Seus dados, permissões e internet*

Antes de tudo, queremos ser transparentes: aqui está cada recurso do celular que o Prismo Drive usa, quando usa e para quê. Você decide o que liberar, e o app continua funcionando sem os recursos opcionais.

**Onde ficam seus dados**

- Sem conta (usuário): rotas, ganhos, carteira, dívidas, metas, manutenção e odômetro ficam só no seu celular. Desinstalou ou apagou os dados do app, tudo some.
- Com conta (Free ou Pro): os mesmos dados também ficam guardados na sua conta, com backup automático. Assim você troca de celular sem perder nada.
- O trajeto das rotas (Detalhes, Pro) fica só no celular: não vai para a conta nem para o backup do Google.
- Não vendemos seus dados e não os usamos para publicidade. Veja tudo nos Termos e na Política de Privacidade (Menu → Ajuda).

**Quando o app usa a internet**

- Conta, backup, pagamento do Pro (Mercado Pago), Indique e ganhe, Suporte e Missões. Com conta, o app também avisa que está em uso e se você está em rota, e envia o app, o dia e os km de cada rota (nunca valores) para as estatísticas e as missões.
- Avisos na hora e comunicados do Prismo Drive (Firebase, do Google).
- Relatório automático de erros: só a mensagem técnica do erro, a tela e a versão. Pode desligar em Configurações → Segurança.
- Mapa do trajeto: as imagens vêm do OpenStreetMap e os endereços das paradas do serviço de endereços do Android.
- Verificar e baixar atualizações (página oficial do Prismo Drive no GitHub) e links que abrem outros apps.

**Permissões, uma por uma**

- Acessibilidade (opcional): faz o Assistente de rotas funcionar. Lê só as telas do iFood e do InDrive. Veja o capítulo seguinte.
- Localização (opcional): mede os km pelo GPS só durante uma rota do iFood ou durante um Turno que você iniciou. Veja o capítulo "Localização".
- Notificações: avisos de dívidas, odômetro, manutenção, meta batida, o lembrete das 20h da meta de quitação (só em dia trabalhado), o aviso de turno esquecido aberto e as notificações fixas do Assistente de rotas e do Turno.
- Instalar apps desconhecidos: só para instalar as atualizações do próprio Prismo Drive. Antes de instalar, o app confere se o arquivo é mesmo do Prismo Drive.
- Iniciar com o celular: depois de reiniciar o aparelho, o app agenda de novo os seus lembretes.
- Vibração: para os avisos e para o alerta de rota.
- Identificador anônimo do aparelho: um código embaralhado (não dá para saber quem você é) usado só para o teste grátis de 3 dias valer uma vez por celular e contra indicações falsas.

> 💡 Você pode rever ou retirar qualquer permissão quando quiser em Configurações do Android → Apps → Prismo Drive → Permissões.

---

## ♿ Acessibilidade: para que serve

*O que o Assistente de rotas lê e o que ele não faz*

O Android só deixa um app ler o que aparece na tela de outro app por meio da Acessibilidade. É ela que permite ao Assistente de rotas ler as ofertas do iFood e do InDrive e mostrar se a rota vale a pena.

**O que o assistente lê**

- Ofertas de rota e de corrida do iFood e do InDrive: valor, km, tempo, número de coletas e entregas e a nota do passageiro.
- A tela "Oba, mais uma rota concluída!" do iFood: o valor ganho e o bônus, para lançar no faturamento e na carteira.
- A tela "EM DESLOCAMENTO" do iFood: só para saber quando a rota começou (tempo e km da rota).

**O que ele NÃO faz**

- Não lê telas de outros apps: banco, WhatsApp, galeria e o resto são ignorados na hora.
- Não guarda senhas, mensagens, endereços ou dados de clientes.
- Não envia as telas pela internet. O que ele lê é processado no celular; só os ganhos que entram no app vão para o backup da sua conta (se você tem conta).
- Não toca em nada no iFood. No InDrive, só toca em "Aceitar" se você ligar o Aceite automático (vem desligado) e a corrida cumprir os seus mínimos.

**Como ligar**

1. No menu do Prismo Drive, toque na sua foto (quando está com o arco vermelho) ou em Assistente de rotas → Ligar.
2. O Android abre a tela de Acessibilidade. Toque em "Apps baixados" (ou "Serviços instalados") → Assistente de Rotas (Prismo Drive).
3. Ative "Usar Assistente de Rotas" e toque em "Permitir" no aviso do Android.
4. Volte ao Prismo Drive: a foto do menu fica com o arco verde e aparece a notificação "Assistente de Rotas · executando em segundo plano".

**Como desligar**

1. Toque na sua foto no menu lateral (arco verde), em "Desligar" na notificação fixa, ou em foto do menu → Desligar assistente.
2. Pronto: o serviço sai da lista da Acessibilidade e o botão flutuante some.

> ⚠️ Alguns apps de banco não abrem enquanto qualquer serviço de Acessibilidade está ligado. Desligue o assistente antes de abrir o banco e ligue de novo depois: é só tocar na sua foto no menu lateral, que liga e desliga.

> 💡 O aviso do Android fala em "controle total" porque é o texto padrão para qualquer serviço de Acessibilidade. O Prismo Drive usa esse acesso só para o que está descrito acima.

<p><img src="https://raw.githubusercontent.com/AndreReal179/Prismo-Drive/main/PrismoDrive/app/src/main/assets/guia/acess1.jpg" width="230" alt="Configurações do Android → Acessibilidade" title="Configurações do Android → Acessibilidade"> <img src="https://raw.githubusercontent.com/AndreReal179/Prismo-Drive/main/PrismoDrive/app/src/main/assets/guia/acess2.jpg" width="230" alt="Ligar e confirmar o controle" title="Ligar e confirmar o controle"> </p>

---

## 📍 Localização: quando e por quê

*Km pelo GPS, só na rota do iFood ou no Turno*

A localização serve só para medir quantos km você rodou: em cada rota do iFood e durante um Turno que você mesmo iniciou. Com isso o app calcula o combustível e quanto você rodou fora de rota.

**Quando o GPS fica ligado**

- Rota do iFood: liga quando aparece "EM DESLOCAMENTO" e desliga em "Oba, mais uma rota concluída!".
- Turno: liga quando você toca em "Iniciar turno" e desliga quando você toca em "Finalizar turno".
- Fora disso o GPS fica desligado. Guardar o trajeto não liga o GPS a mais, então não gasta mais bateria.
- Enquanto mede, aparece uma notificação ("Medindo km da rota" ou "Turno em andamento") com os km até ali.
- Se a rota do iFood for cancelada e a tela de entrega não aparecer mais, o GPS desliga sozinho em até 2 horas.

**O que é guardado**

- A soma dos km de cada rota e de cada turno.
- No Pro, o trajeto (os mesmos pontos usados para medir os km) para os detalhes da rota na Linha do tempo. Fica só no celular, é apagado sozinho em 120 dias e você pode apagar quando quiser.
- Sem o Pro o trajeto não é usado: só os km.

**Como permitir**

1. Turno: ao tocar em "Iniciar turno" pela primeira vez, o app pede a localização. Escolha "Durante o uso do app".
2. Rotas do iFood: Menu ☰ do Assistente de rotas → Configurações → aba iFood → Km da rota (GPS) → "Permitir localização", e depois "Permitir o tempo todo" (necessário para medir com a tela apagada).
3. Para retirar: Configurações do Android → Apps → Prismo Drive → Permissões → Localização → Não permitir.

**Sem localização**

O app usa o km que o iFood mostra na oferta (selo ESTIMADO na Linha do tempo). Ele não conta desvios, mas tudo continua funcionando.

> 💡 Na Linha do tempo, o selo GPS mostra que os km foram medidos e o selo ESTIMADO mostra que vieram da oferta. Com GPS e Pro, toque em cima da rota para abrir os detalhes.

<p><img src="https://raw.githubusercontent.com/AndreReal179/Prismo-Drive/main/PrismoDrive/app/src/main/assets/guia/loc1.jpg" width="230" alt="1º pedido: durante o uso" title="1º pedido: durante o uso"> <img src="https://raw.githubusercontent.com/AndreReal179/Prismo-Drive/main/PrismoDrive/app/src/main/assets/guia/loc2.jpg" width="230" alt="Para medir com a tela apagada: o tempo todo" title="Para medir com a tela apagada: o tempo todo"> <img src="https://raw.githubusercontent.com/AndreReal179/Prismo-Drive/main/PrismoDrive/app/src/main/assets/guia/km_notif.jpg" width="230" alt="Enquanto mede, a notificação fica visível" title="Enquanto mede, a notificação fica visível"> </p>

---

## 📊 Uso do app, rotas e missões (só com conta)

Enquanto o app está aberto, ele avisa a cada poucos minutos que você está usando o app e se está em uma rota do iFood ou do InDrive (só com o assistente de rotas ligado). De cada rota vai só o app, o dia e os km: **nenhum valor de ganho, gasto, gorjeta ou endereço sai do celular por isso**. Esses dados contam quantas pessoas usam o app e alimentam as Missões. Excluir a conta apaga tudo.
