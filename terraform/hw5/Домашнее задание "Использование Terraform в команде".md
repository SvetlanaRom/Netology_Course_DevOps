# Задание 1
tflint  
1. Рекомендуется указать версию провайдера  
   <img width="1219" height="279" alt="image" src="https://github.com/user-attachments/assets/b312223c-0f91-4254-8300-102bae7580dd" />  

2. Переменная объявлена, но не используется  
   <img width="1211" height="210" alt="image" src="https://github.com/user-attachments/assets/8189bdfa-e2f1-4988-85bc-5358ae613e9a" />  

3. Тут используется ссылка на main репозиторий. Вместо main репозитория лучше указывать определенный тег или хеш коммита  
   <img width="1213" height="242" alt="image" src="https://github.com/user-attachments/assets/5b09285c-6f46-4378-b8c2-a90d571f2530" />  
  
checkov  
1. Тут используется ссылка на main репозиторий. Вместо main репозитория лучше указывать определенный тег или хеш коммита  
   <img width="770" height="105" alt="image" src="https://github.com/user-attachments/assets/588fedd9-5c98-4c91-a668-721f0a988588" />  
   <img width="925" height="108" alt="image" src="https://github.com/user-attachments/assets/f096a57b-d41a-4d04-8246-5b78235e1bb8" />  

2. Остальные проверки прошли успешно  
   <img width="1082" height="302" alt="image" src="https://github.com/user-attachments/assets/3047ee5d-79dd-4c82-8b0d-5768cad363d2" />  
   <img width="1192" height="332" alt="image" src="https://github.com/user-attachments/assets/d73ca256-e581-4a04-b87a-f5c95b5b7861" />

# Задание 2
2. Скриншот процесса настройки и миграции. Дполнительно были определены переменные окружения AWS_ACCESS_KEY_ID и AWS_SECRET_ACCESS_KEY  
   <img width="1189" height="809" alt="image" src="https://github.com/user-attachments/assets/2dc19d4d-17b5-44f3-baa6-e25aa5d6ed95" />

3. Изменения в ветку внесены  
   <img width="378" height="380" alt="image" src="https://github.com/user-attachments/assets/0d9965a8-f60f-4806-8507-58be3025e794" />

4-5. terraform console больше не делает блокировку state файла, так как работает только на чтение, поэтому блокировка state была достигнута другим путем.  
     В одном окне терминала  
     <img width="1154" height="428" alt="image" src="https://github.com/user-attachments/assets/ee2c85ee-539a-4658-9935-f4966747153d" />  

     В другом окне терминала  
     <img width="1388" height="544" alt="image" src="https://github.com/user-attachments/assets/4d836032-ee44-4880-aa1e-1b7fd8de33bd" />  

6. Принудительно разблокировала state  
   <img width="1291" height="309" alt="image" src="https://github.com/user-attachments/assets/b81d3380-ebb6-49d3-b978-ec55f2b3e785" />  
   <img width="1023" height="628" alt="image" src="https://github.com/user-attachments/assets/cc8571fe-c334-43aa-a895-34cbfd7012f6" />  
   
# Задание 3
1. Создание новой ветки  
   <img width="921" height="50" alt="image" src="https://github.com/user-attachments/assets/31d44938-a668-4af5-aa78-74a7e3752a5e" />

2. tflint выдал следующие предупреждения: устаревший синтаксис интерполяции, не указаны версии для провайдеров. Для исправления указала версии    
   <img width="1421" height="676" alt="image" src="https://github.com/user-attachments/assets/df0eadc5-bec2-437e-9656-ecd70803e30b" />  
   <img width="483" height="259" alt="image" src="https://github.com/user-attachments/assets/aaa77c48-d981-482b-8aef-1eba1360fe4c" />  

   Checkov.  
   Несколько ошибок с типом: Ensure Terraform module sources use a tag with a version number/Ensure Terraform module sources use a commit hash. Для исправления указала hash    
   <img width="1230" height="455" alt="image" src="https://github.com/user-attachments/assets/7dfd0915-7dcf-4802-b334-aabb64acf1b4" />
   <img width="1332" height="100" alt="image" src="https://github.com/user-attachments/assets/458adf3d-a34d-441c-bb7e-220839f70c1e" />  

   И одна ошибка с типом Ensure security group is assigned to database cluster (к кластеру базы данных MySQL в Yandex Cloud не привязана ни одна группа безопасности). Для испраления добавила группу безопасности.  
   <img width="986" height="615" alt="image" src="https://github.com/user-attachments/assets/acc20975-bd7c-4dd0-97fe-65dfebc662be" />   
   <img width="641" height="192" alt="image" src="https://github.com/user-attachments/assets/71c5d72d-65b1-4313-904a-af6489af7c47" />

   commit  
   <img width="943" height="54" alt="image" src="https://github.com/user-attachments/assets/bcc04777-a089-40c1-ad44-afa3c3145df2" />

3-4. PR сделан  
    <img width="1097" height="880" alt="image" src="https://github.com/user-attachments/assets/ab49cac1-95dc-481b-a883-42a3a5a7dfb1" />  

5. Ссылка на PR: https://github.com/SvetlanaRom/terraform_hw/pull/2

# Задание 4
Верные значения  
<img width="1097" height="583" alt="image" src="https://github.com/user-attachments/assets/aedc5da3-2425-421d-82c3-98ef0ac588d3" />  
<img width="844" height="236" alt="image" src="https://github.com/user-attachments/assets/669f91b9-42f2-434d-aa64-92579291d288" />  

Неверные значения  
<img width="1125" height="592" alt="image" src="https://github.com/user-attachments/assets/7ecbc5bf-2b4d-4444-b661-07c1b997d9e5" />  
<img width="861" height="677" alt="image" src="https://github.com/user-attachments/assets/e94b881c-10c2-48cc-9a2f-f41277b9a5bc" />

Ссылка на код с переменными: https://github.com/SvetlanaRom/terraform_hw/blob/e6e01fcf075da44aa0b8678432d59fd569424b8e/05/src1/variables.tf 

# Задание 5
Верные значения  
<img width="1332" height="782" alt="image" src="https://github.com/user-attachments/assets/1ceefcd0-a01a-460a-b833-30fcb3da24c1" />  
<img width="842" height="208" alt="image" src="https://github.com/user-attachments/assets/3a2c540d-a8a5-4c88-881b-1765084a1e52" />  

Неверные значения  
<img width="1322" height="780" alt="image" src="https://github.com/user-attachments/assets/8ace24d5-80ca-439b-951d-5588663f723c" />  
<img width="861" height="644" alt="image" src="https://github.com/user-attachments/assets/def629f4-5d9b-44a1-a8c8-be21f259be0a" />  

Ссылка на код с переменными: https://github.com/SvetlanaRom/terraform_hw/blob/e6e01fcf075da44aa0b8678432d59fd569424b8e/05/src1/variables.tf 

# Задание 6
Создание инфраструктуры через TeamCity  
<img width="1013" height="483" alt="image" src="https://github.com/user-attachments/assets/95b4a97d-8096-47fa-a5e0-4e21b7d67f4e" />  
<img width="1363" height="83" alt="image" src="https://github.com/user-attachments/assets/c5df92a8-90d5-4a11-8ff0-8021d176e52e" />  

Триггер для автоматического изменения инфраструктуры при изменении репозитория  
<img width="1156" height="247" alt="image" src="https://github.com/user-attachments/assets/25c2d904-fe4c-4179-8912-9cccd009462d" />  
  
Полученная инфраструктура  
<img width="1557" height="481" alt="image" src="https://github.com/user-attachments/assets/bb2ccf07-1b87-4845-9066-db149ad54801" />  
<img width="1389" height="844" alt="image" src="https://github.com/user-attachments/assets/51f69dd6-287d-45b4-b68c-6eb8e31f6637" />  

Удаление инфраструктуры  
<img width="1394" height="518" alt="image" src="https://github.com/user-attachments/assets/ecd438d7-de12-4170-83e6-2df047fe3589" />  
Ручной запуск сборки  
<img width="1431" height="1013" alt="image" src="https://github.com/user-attachments/assets/ac4bba3e-3b43-4cbc-9b2a-d5466c3a4eba" />  

Ссылка на код, который применялся для создания инфраструктуры: https://github.com/SvetlanaRom/terraform_hw/tree/e6e01fcf075da44aa0b8678432d59fd569424b8e/05/src1  
Но этот код применялся до выполнения задания 7, поэтому часть с s3 bucket там не применялась. Для того, чтобы у меня каждый build смотрел на один и тот же state, я для каждого build настроила общую рабочую директорию (Checkout directory) /opt/buildagent/work/terraform_shared.   

# Задание 7
## Создание рутового модуля s3
Для root модуля s3 я использовала предложенный нам ранее модуль s3, немного его дописав.  
<img width="357" height="500" alt="image" src="https://github.com/user-attachments/assets/815bd009-3a59-4ad7-94e2-29a1aaa62edd" />  

Добавила файл с секретными переменными personal.auto.tfvars.  

Добавила провайдера.  
<img width="557" height="376" alt="image" src="https://github.com/user-attachments/assets/6b19e4c1-a3dc-4292-be30-3db61a26aaf3" />  

Добавила переменные.  
<img width="1287" height="691" alt="image" src="https://github.com/user-attachments/assets/8b9a917c-b890-4cce-800d-6e284de5fcb6" />  

Задала значения для переменных  
<img width="578" height="270" alt="image" src="https://github.com/user-attachments/assets/2a64aef7-6c38-415b-98b6-99e9fdaa0610" />  

Добавила выходные значения.  
<img width="1213" height="1031" alt="image" src="https://github.com/user-attachments/assets/6a9b627d-a3b2-4771-b95c-44a6964593c1" />  

Добавила создание сервисного аккаунта  
<img width="953" height="484" alt="image" src="https://github.com/user-attachments/assets/01827026-3532-4f21-adfc-c0c362ec5017" />  

## Запуск этого можуля
Выходные значения после запуска  
<img width="822" height="655" alt="image" src="https://github.com/user-attachments/assets/ebb007b5-f21c-4e30-91ed-7e0021da205a" />  

Чтобы получить секрет выполнила команду  
<img width="1113" height="27" alt="image" src="https://github.com/user-attachments/assets/8e2f2472-41a0-4ffb-84fc-5eee5fedbba4" />  

Секреты указала в переменных окружения AWS_ACCESS_KEY_ID и AWS_SECRET_ACCESS_KEY.  

## Изменение настроек основного проекта  
<img width="960" height="548" alt="image" src="https://github.com/user-attachments/assets/de7b7fc6-02f0-485e-a5f0-f28c8ab64005" />

## Запуск основного проекта  
<img width="998" height="527" alt="image" src="https://github.com/user-attachments/assets/44a1d387-0c8a-4d3a-8b10-270ef849d70f" />  
<img width="1071" height="381" alt="image" src="https://github.com/user-attachments/assets/a909fbc4-4ba2-42bb-acf5-6a6df915f5bb" />  

## Bucket на яндексе
<img width="1553" height="706" alt="image" src="https://github.com/user-attachments/assets/9a030f96-887c-43c6-b450-2f97f812c1a6" />

## Ссылки
Ссылка на код с root модулей s3: https://github.com/SvetlanaRom/terraform_hw/tree/e6e01fcf075da44aa0b8678432d59fd569424b8e/05/src1  
Ссылка на весь код для дз: https://github.com/SvetlanaRom/terraform_hw/tree/e6e01fcf075da44aa0b8678432d59fd569424b8e/05  






















