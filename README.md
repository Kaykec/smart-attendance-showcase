# 🎓 Smart Attendance: O Fim da Chamada Manual e do Relógio de Ponto Físico

Bem-vindo ao código-fonte do **Smart Attendance**! Este é um sistema completo e moderno criado para automatizar e proteger tanto o **registro de presença de alunos** quanto o **controle de jornada de professores e funcionários** em instituições de ensino e empresas.

Diga adeus ao tempo perdido chamando nomes em uma lista de papel e aos antigos relógios de ponto de parede. Com este aplicativo, a entrada, saída e a presença na sala de aula são registradas em segundos direto do smartphone do usuário, garantindo precisão total de quem está no local certo.

## 🌟 O que o aplicativo faz? (Principais Funcionalidades)

* **⏳ Controle de Ponto (Professores/Staff):** O professor ou funcionário pode "bater o ponto" na entrada e saída da instituição. O sistema de Geofencing exige uma margem rígida (ex: 100 metros) garantindo que o colaborador está fisicamente no prédio para iniciar sua jornada.
* **🙋‍♂️ Registro de Presença (Alunos):** O aluno registra sua própria presença na aula de forma rápida. O botão só é liberado se o GPS confirmar que ele está dentro do campus (ex: margem de 300 metros).
* **🤳 Validação por Biometria Facial (IA):** Integração com Inteligência Artificial para confirmar que o dono do celular é realmente o aluno ou funcionário cadastrado, blindando o sistema contra fraudes (como um celular passando de mão em mão).
* **👨‍🏫 Painel de Gestão e Aulas:** Uma interface limpa onde o professor abre a aula para check-in e acompanha o status da turma em tempo real.
* **📊 Geração de Relatórios Oficiais:** Todos os dados de ponto e presença ficam salvos e organizados no banco de dados, prontos para serem exportados e enviados ao RH ou à Coordenação.

---

## 🛠️ Especificações Técnicas e Guia de Instalação

*Este projeto foi construído no FlutterFlow com backend relacional em Supabase. Siga os passos abaixo para conectar o template ao seu próprio banco de dados e chaves de API.*

### 1. Configurando o Banco de Dados (Supabase)
O sistema exige um banco de dados robusto para armazenar os logs de ponto e presença.
1. Crie uma conta gratuita no [Supabase](https://supabase.com).
2. Crie um novo projeto e vá na aba **SQL Editor**.
3. Copie o conteúdo do arquivo `banco_de_dados.sql` (incluso neste pacote) e rode no editor para criar as tabelas de Usuários, Aulas, Presenças e Ponto.
4. Vá em **Project Settings > API** e copie a sua `URL` e `anon_key`.
5. No FlutterFlow, vá em **Settings > Supabase**, cole suas chaves e clique em *Get Schema*.

### 2. Configurando a Geolocalização (GPS de Dupla Camada)
O aplicativo usa a fórmula de Haversine para calcular distâncias com precisão e possui raios diferentes para funcionários e alunos. Para adaptar à sua estrutura:
1. No FlutterFlow, abra a aba **Action Flow** dos botões de Ponto (Professor) e Presença (Aluno).
2. Na *Conditional Action*, altere os parâmetros `targetLat` e `targetLng` para as coordenadas reais (Latitude e Longitude) da sua sede.
3. Ajuste o parâmetro `raioMetros` (Recomendamos `100.0` para o ponto dos professores e `300.0` para a presença dos alunos, absorvendo a perda de sinal dentro das salas).

### 3. Conectando a IA de Reconhecimento Facial
Para proteger a segurança financeira do projeto, este template é entregue sem chaves de API embutidas. Você precisará conectar o seu provedor de Biometria Facial preenchendo as suas credenciais diretamente nas páginas de check-in.

1. Gere a sua **API Key** e **API Secret** no provedor de IA Facial da sua escolha (ex: AWS Rekognition, Luxand, Face++, etc.).
2. No FlutterFlow, abra a página **`MarcarPresenca`** (tela do aluno) e selecione o botão de confirmar a presença/foto.
3. Abra o painel de **Action Flow** deste botão.
4. Localize a ação de `Backend Call` chamada **`API (CompararRostos)`**.
5. No menu de propriedades dessa ação (à direita), localize as variáveis **`apiKey`** e **`apiSecret`**. Apague os valores de teste e cole as suas chaves reais.
6. Repita os passos 2 a 5 na página **`MarcarPontoProfessor`** para habilitar a biometria no controle de jornada dos funcionários.

### 4. Configurando o Google Maps
O aplicativo utiliza widgets de mapa nativos. Para que eles funcionem no seu projeto final:
1. Crie uma conta no [Google Cloud Console](https://console.cloud.google.com/).
2. Ative a **Maps SDK for Android**, **Maps SDK for iOS** e **Maps JavaScript API**.
3. Gere as suas credenciais (API Keys).
4. No FlutterFlow, vá em **Settings > Integrations > Google Maps** e cole as suas chaves nos respectivos campos.

### 5. Compilando o Aplicativo (Deploy)
1. Vá em **Settings > Mobile Deployment**.
2. Atualize o nome do pacote (Package Name) para o nome da sua instituição/empresa.
3. Clique em **Deploy** ou gere o arquivo `.APK` / `.AAB` para as lojas de aplicativos.

---
*Desenvolvido com foco em segurança antifraude, escalabilidade e design premium.*
