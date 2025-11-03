# 3. Cenários de Utilização

Apresentamos dois cenários positivos (uso bem-sucedido) e dois negativos (limitações conhecidas). Cada narrativa destaca expectativas e cuidados para usuários e mantenedores.

## 3.1 Cenário Positivo 1 — Aula sobre Magnetismo
Maria, professora do 9º ano, quer ilustrar o conceito de declinação magnética. Ela abre o módulo **Magnetismo Terrestre**, seleciona “Declinação” no menu “Gráfico do mapa” e ajusta a data para o ano atual. Durante a aula, ela pede aos alunos que cliquem em diferentes pontos do mapa para comparar valores. Ao final, exporta a imagem pelo botão “Salvar imagem” para incluir nos materiais didáticos. A atividade ocorre sem contratempos e os estudantes compreendem o fenômeno.

## 3.2 Cenário Positivo 2 — Estudo Noturno de Satélites Jovianos
João, estudante de astronomia, precisa observar eclipses de Io e Europa. Ele acessa **Satélites de Júpiter**, carrega os eventos do mês e utiliza o controle deslizante para ajustar a data/hora. Observa as órbitas em 3D, ativa/desativa traços e anota os horários em que os fenômenos ocorrem. Em seguida, gera o PDF de eventos para consulta offline. O módulo responde rapidamente e ajuda João a planejar sua observação com o telescópio.

## 3.3 Cenário Negativo 1 — Dependência de Dados Externos
Carla viaja para uma região sem internet e tenta abrir o módulo **Marés** para consultar informações de um porto. Como os dados são obtidos por scraping em tempo real, a falta de conexão impede o carregamento da tabela. O manual recomenda fazer o download prévio do CSV ou PDF como contingência.

## 3.4 Cenário Negativo 2 — Navegador desatualizado
Paulo utiliza um navegador desatualizado que bloqueia recursos WebGL por padrão. Ao abrir o módulo **Movimentos da Terra**, a tela exibe a mensagem de ausência de suporte WebGL (overlay padrão do sistema). O manual orienta atualizar o navegador ou habilitar WebGL nas configurações. Enquanto isso não ocorre, Paulo não consegue aproveitar a visualização 3D.
