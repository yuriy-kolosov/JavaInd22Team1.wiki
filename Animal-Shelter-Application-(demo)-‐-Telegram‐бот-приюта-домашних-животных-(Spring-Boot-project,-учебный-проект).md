# Описание проекта
## Правила работы приюта
### Основные положения
Приют домашних животных (далее – Приют) – некоммерческая организация, осуществляющая прием, содержание и передачу на усыновление домашних животных (кошек и собак) заинтересованным гражданам (далее – усыновителям).
Приют предоставляет возможность получения информации о содержащихся в нем животных потенциальным усыновителям для осуществления ими выбора животного перед принятием соответствующего решения.
Приют может отказать потенциальному усыновителю в усыновлении выбранного им животного в соответствии с настоящими правилами (далее – Правила).
### Порядок работы с обращениями усыновителей
Приют осуществляет процедуру усыновления домашних животных на основе обращения граждан– потенциальных усыновителей в Приют.
Обращения граждан в Приют осуществляются с помощью специального канала связи, организованного в мессенджере Telegram.
При обращении в Приют потенциальному усыновителю необходимо предъявить (в электронном виде):
- копию документа, удостоверяющего личность (общегражданский паспорт),
- информацию о предполагаемых условиях содержания животного (фото и краткое описание).
Приют предоставляет список животных для усыновления.
Приют по запросу потенциального усыновителя предоставляет ему дополнительную информацию:
- правила знакомства с животным до получения его из приюта,
- список рекомендаций по транспортировке животного, обустройству места содержания животного (в том числе с ограниченными возможностями, - по зрению, передвижению и т.п.), первичному обращению с животным,
- рекомендации и контакты проверенных кинологов для последующего обращения к ним.
- Приют информирует потенциального усыновителя о возможных причинах отказа в получении животного.
- Приют принимает решение о возможности усыновления животного или отказе в усыновлении с срок не более 3-х рабочих дней.
В случае положительного решения об усыновлении животного Приют дает возможность усыновителю подготовить место содержания животного в срок до 30 календарных дней. В случае неготовности усыновителя забрать животное из Приюта по истечении данного срока решение об усыновлении аннулируется.
### Порядок сопровождения процедуры усыновления
Приют устанавливает испытательный срок, в течение которого он сопровождает содержание животного у усыновителя, длительностью 30 календарных дней.
Усыновитель в течение испытательного срока обязуется направлять в Приют ежедневный отчет в электронной форме, содержащий следующую информацию:
дневной рацион животного,
данные об общем самочувствии животного и привыкании к новому месту содержания,
данные об изменениях в поведении: отказ от старых привычек, приобретение новых.
Приют выявляет возможные недостатки (нерегулярное и/или неполное информирование Приюта и др.) прохождения испытательного срока и информирует о них усыновителя.
В случае выявления недостатков прохождения испытательного срока (п. 3.3 настоящих Правил) Приют:
может назначить проверку условий содержания животного на месте его нахождения,
либо
продлить испытательный срок на дополнительный период от 14 до 30 календарных дней,
аннулировать решение об усыновлении и забрать животное в Приют.
По окончании успешного прохождения испытательного срока Приют информирует об этом усыновителя.
### Реквизиты и контактные данные
Приют «100 друзей».
г. Светлогорск.
ул. Доброслободская, владение 1.
Время посещения:	пн – пт: 09:00 – 18:00,
			сб – вс: 10:00 – 19:00
## Функционал приложения
### Telegram-бот
Telegram-бот предназначен для:
- приема обращений клиентов и их регистрации
- сопровождения клиентов в процессе выбора и усыновления животного
- сопровождения клиентов в процессе адаптации животного на новом месте содержания
- обеспечения взаимодействия клиентов с волонтерами приюта (при необходимости)
## Процедура сопровождения испытательного срока усыновителей
### Основные положения
- Процедура сопровождения испытательного срока усыновителей Приюта домашних животных (далее – Приют) реализуется приложением Telegram-Bot (Spring Boot Application) для обеспечения взаимодействия Приюта с усыновителями животных согласно Правилам работы Приюта от 18 августа 2024 (далее – «Правила»).
- В контексте настоящего документа усыновителями признаются заинтересованные граждане, обратившиеся в Приют согласно Правилам Приюта, получившие необходимые рекомендации по выбору животных, осуществившие выбор животного и получившие одобрение Приюта на получение этого животного. Усыновители действуют согласно Правилам, предусматривающим настоящую процедуру сопровождения усыновителей (далее – «Процедура»).
### Порядок сопровождения усыновителей
- Устанавливаемый настоящей Процедурой порядок сопровождения испытательного срока усыновителей действует на период до окончания адаптации животного к новому месту содержания (далее – «Период адаптации»), определяющего длительность испытательного срока, устанавливаемого усыновителю согласно Правилам.
- Период адаптации устанавливается в соответствии с Правилами следующим образом.
-- Стандартный Период адаптации принимается равным 30 календарным дням. Стандартный период действует для всех усыновителей, не допустивших нарушения графика подготовки и передачи ежедневных отчетов о содержании животного (далее – «Отчет») в Приют, при одобрении содержания всех предоставленных отчетов Приютом.
-- При наличии замечаний со стороны Приюта по причинам, связанным как с нарушением установленного графика подготовки и передачи в Приют Отчетов, так и с содержанием этих Отчетов, Приют вправе назначить усыновителю увеличенный Период адаптации.
-- Увеличенный период адаптации может превышать длительность стандартного Периода на величину от 14 до 30 календарных дней. Длительность увеличенного Периода адаптации устанавливается Приютом согласно настоящему документу.
- При фиксации Приютом единовременного (первоначального) нарушения порядка ежедневной передачи Отчетов Приют выносит усыновителю предупреждение о нарушении, - с рекомендацией исключения в дальнейшем порядка передачи Отчетов (далее – «Предупреждение»). Если в дальнейшем усыновитель не допускает нарушений, за ним сохраняется стандартный Период адаптации.
- В случае повторного нарушения Приют выносит решение о необходимости очного посещения места содержания животного волонтером Приюта. По результатам очного посещения Приют выносит одно из следующих решений (см. п. 2.5):
-- Период адаптации увеличивается на 14 календарных дней.
-- Период адаптации увеличивается на 30 календарных дней.
-- Гражданин теряет статус усыновителя и обязан возвратить животное в Приют.
- Решение об увеличении Периода адаптации (испытательного срока) принимается Приютом по окончании первоначального периода в 30 календарных дней.
Приют принимает одно из следующих решений.
-- Испытательный срок усыновителем пройден.
-- Назначает дополнительный срок, - в том числе, если это применимо, с учетом результатов очного посещения места содержания животного (см. п. 2.4).
-- Гражданин теряет статус усыновителя и обязан возвратить животное в Приют.
### Дополнительная информация
- Процедура сопровождения усыновителей производится с участием волонтеров Приюта, также действующих согласно Правилам Приюта.
Волонтеры, при необходимости и согласно Правилам, взаимодействуют с усыновителями, направляют в их адрес необходимую информацию о Приюте, рекомендации, запросы дополнительной отчетной информации и содержании животного (текст или фото), посещают места содержания животных.
Каждому усыновителю назначается определенный волонтер, который сопровождает усыновителя в течение всего испытательного срока.
### REST API
REST API применяется для обеспечения процесса администрирования приложения с помощью интернет-браузера
<html xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:x="urn:schemas-microsoft-com:office:excel"
xmlns="http://www.w3.org/TR/REC-html40">

<head>

<meta name=ProgId content=Excel.Sheet>
<meta name=Generator content="Microsoft Excel 15">
<link id=Main-File rel=Main-File
href="file:///C:/Users/DELL3/AppData/Local/Temp/msohtmlclip1/01/clip.htm">
<link rel=File-List
href="file:///C:/Users/DELL3/AppData/Local/Temp/msohtmlclip1/01/clip_filelist.xml">
<style>
<!--table
	{mso-displayed-decimal-separator:"\,";
	mso-displayed-thousand-separator:" ";}
@page
	{margin:.75in .7in .75in .7in;
	mso-header-margin:.3in;
	mso-footer-margin:.3in;}
tr
	{mso-height-source:auto;}
col
	{mso-width-source:auto;}
br
	{mso-data-placement:same-cell;}
td
	{padding-top:1px;
	padding-right:1px;
	padding-left:1px;
	mso-ignore:padding;
	color:black;
	font-size:11.0pt;
	font-weight:400;
	font-style:normal;
	text-decoration:none;
	font-family:Calibri, sans-serif;
	mso-font-charset:204;
	mso-number-format:General;
	text-align:general;
	vertical-align:bottom;
	border:none;
	mso-background-source:auto;
	mso-pattern:auto;
	mso-protection:locked visible;
	white-space:nowrap;
	mso-rotate:0;}
.xl63
	{vertical-align:middle;}
.xl64
	{mso-number-format:0;
	vertical-align:middle;}
.xl65
	{mso-number-format:"\@";
	vertical-align:middle;}
.xl66
	{mso-number-format:"\@";
	vertical-align:middle;
	border:.5pt solid windowtext;
	background:#DDEBF7;
	mso-pattern:black none;}
.xl67
	{mso-number-format:"\@";
	vertical-align:middle;
	border:.5pt solid windowtext;
	background:#FCE4D6;
	mso-pattern:black none;}
.xl68
	{mso-number-format:"\@";
	vertical-align:middle;
	border:.5pt solid windowtext;
	background:#E2EFDA;
	mso-pattern:black none;}
.xl69
	{mso-number-format:"\@";
	vertical-align:middle;
	border:.5pt solid windowtext;
	background:#FFF2CC;
	mso-pattern:black none;}
.xl70
	{mso-number-format:0;
	vertical-align:middle;
	border-top:1.0pt solid windowtext;
	border-right:.5pt solid windowtext;
	border-bottom:.5pt solid windowtext;
	border-left:1.0pt solid windowtext;
	background:#DDEBF7;
	mso-pattern:black none;}
.xl71
	{mso-number-format:"\@";
	vertical-align:middle;
	border-top:1.0pt solid windowtext;
	border-right:.5pt solid windowtext;
	border-bottom:.5pt solid windowtext;
	border-left:.5pt solid windowtext;
	background:#DDEBF7;
	mso-pattern:black none;}
.xl72
	{mso-number-format:"\@";
	vertical-align:middle;
	border-top:1.0pt solid windowtext;
	border-right:1.0pt solid windowtext;
	border-bottom:.5pt solid windowtext;
	border-left:.5pt solid windowtext;
	background:#DDEBF7;
	mso-pattern:black none;}
.xl73
	{mso-number-format:0;
	vertical-align:middle;
	border-top:.5pt solid windowtext;
	border-right:.5pt solid windowtext;
	border-bottom:.5pt solid windowtext;
	border-left:1.0pt solid windowtext;
	background:#DDEBF7;
	mso-pattern:black none;}
.xl74
	{mso-number-format:"\@";
	vertical-align:middle;
	border-top:.5pt solid windowtext;
	border-right:1.0pt solid windowtext;
	border-bottom:.5pt solid windowtext;
	border-left:.5pt solid windowtext;
	background:#DDEBF7;
	mso-pattern:black none;}
.xl75
	{mso-number-format:0;
	vertical-align:middle;
	border-top:.5pt solid windowtext;
	border-right:.5pt solid windowtext;
	border-bottom:none;
	border-left:1.0pt solid windowtext;
	background:#DDEBF7;
	mso-pattern:black none;}
.xl76
	{mso-number-format:"\@";
	vertical-align:middle;
	border-top:.5pt solid windowtext;
	border-right:.5pt solid windowtext;
	border-bottom:none;
	border-left:.5pt solid windowtext;
	background:#DDEBF7;
	mso-pattern:black none;}
.xl77
	{mso-number-format:"\@";
	vertical-align:middle;
	border-top:.5pt solid windowtext;
	border-right:1.0pt solid windowtext;
	border-bottom:none;
	border-left:.5pt solid windowtext;
	background:#DDEBF7;
	mso-pattern:black none;}
.xl78
	{mso-number-format:0;
	vertical-align:middle;
	border-top:1.0pt solid windowtext;
	border-right:.5pt solid windowtext;
	border-bottom:.5pt solid windowtext;
	border-left:1.0pt solid windowtext;
	background:#FCE4D6;
	mso-pattern:black none;}
.xl79
	{mso-number-format:"\@";
	vertical-align:middle;
	border-top:1.0pt solid windowtext;
	border-right:.5pt solid windowtext;
	border-bottom:.5pt solid windowtext;
	border-left:.5pt solid windowtext;
	background:#FCE4D6;
	mso-pattern:black none;}
.xl80
	{mso-number-format:"\@";
	vertical-align:middle;
	border-top:1.0pt solid windowtext;
	border-right:1.0pt solid windowtext;
	border-bottom:.5pt solid windowtext;
	border-left:.5pt solid windowtext;
	background:#FCE4D6;
	mso-pattern:black none;}
.xl81
	{mso-number-format:0;
	vertical-align:middle;
	border-top:.5pt solid windowtext;
	border-right:.5pt solid windowtext;
	border-bottom:.5pt solid windowtext;
	border-left:1.0pt solid windowtext;
	background:#FCE4D6;
	mso-pattern:black none;}
.xl82
	{mso-number-format:"\@";
	vertical-align:middle;
	border-top:.5pt solid windowtext;
	border-right:1.0pt solid windowtext;
	border-bottom:.5pt solid windowtext;
	border-left:.5pt solid windowtext;
	background:#FCE4D6;
	mso-pattern:black none;}
.xl83
	{mso-number-format:0;
	vertical-align:middle;
	border-top:.5pt solid windowtext;
	border-right:.5pt solid windowtext;
	border-bottom:1.0pt solid windowtext;
	border-left:1.0pt solid windowtext;
	background:#FCE4D6;
	mso-pattern:black none;}
.xl84
	{mso-number-format:"\@";
	vertical-align:middle;
	border-top:.5pt solid windowtext;
	border-right:.5pt solid windowtext;
	border-bottom:1.0pt solid windowtext;
	border-left:.5pt solid windowtext;
	background:#FCE4D6;
	mso-pattern:black none;}
.xl85
	{mso-number-format:"\@";
	vertical-align:middle;
	border-top:.5pt solid windowtext;
	border-right:1.0pt solid windowtext;
	border-bottom:1.0pt solid windowtext;
	border-left:.5pt solid windowtext;
	background:#FCE4D6;
	mso-pattern:black none;}
.xl86
	{mso-number-format:0;
	vertical-align:middle;
	border-top:1.0pt solid windowtext;
	border-right:.5pt solid windowtext;
	border-bottom:.5pt solid windowtext;
	border-left:1.0pt solid windowtext;
	background:#E2EFDA;
	mso-pattern:black none;}
.xl87
	{mso-number-format:"\@";
	vertical-align:middle;
	border-top:1.0pt solid windowtext;
	border-right:.5pt solid windowtext;
	border-bottom:.5pt solid windowtext;
	border-left:.5pt solid windowtext;
	background:#E2EFDA;
	mso-pattern:black none;}
.xl88
	{mso-number-format:"\@";
	vertical-align:middle;
	border-top:1.0pt solid windowtext;
	border-right:1.0pt solid windowtext;
	border-bottom:.5pt solid windowtext;
	border-left:.5pt solid windowtext;
	background:#E2EFDA;
	mso-pattern:black none;}
.xl89
	{mso-number-format:0;
	vertical-align:middle;
	border-top:.5pt solid windowtext;
	border-right:.5pt solid windowtext;
	border-bottom:.5pt solid windowtext;
	border-left:1.0pt solid windowtext;
	background:#E2EFDA;
	mso-pattern:black none;}
.xl90
	{mso-number-format:"\@";
	vertical-align:middle;
	border-top:.5pt solid windowtext;
	border-right:1.0pt solid windowtext;
	border-bottom:.5pt solid windowtext;
	border-left:.5pt solid windowtext;
	background:#E2EFDA;
	mso-pattern:black none;}
.xl91
	{mso-number-format:0;
	vertical-align:middle;
	border-top:.5pt solid windowtext;
	border-right:.5pt solid windowtext;
	border-bottom:1.0pt solid windowtext;
	border-left:1.0pt solid windowtext;
	background:#E2EFDA;
	mso-pattern:black none;}
.xl92
	{mso-number-format:"\@";
	vertical-align:middle;
	border-top:.5pt solid windowtext;
	border-right:.5pt solid windowtext;
	border-bottom:1.0pt solid windowtext;
	border-left:.5pt solid windowtext;
	background:#E2EFDA;
	mso-pattern:black none;}
.xl93
	{mso-number-format:"\@";
	vertical-align:middle;
	border-top:.5pt solid windowtext;
	border-right:1.0pt solid windowtext;
	border-bottom:1.0pt solid windowtext;
	border-left:.5pt solid windowtext;
	background:#E2EFDA;
	mso-pattern:black none;}
.xl94
	{mso-number-format:0;
	vertical-align:middle;
	border-top:1.0pt solid windowtext;
	border-right:.5pt solid windowtext;
	border-bottom:.5pt solid windowtext;
	border-left:1.0pt solid windowtext;
	background:#FFF2CC;
	mso-pattern:black none;}
.xl95
	{mso-number-format:"\@";
	vertical-align:middle;
	border-top:1.0pt solid windowtext;
	border-right:.5pt solid windowtext;
	border-bottom:.5pt solid windowtext;
	border-left:.5pt solid windowtext;
	background:#FFF2CC;
	mso-pattern:black none;}
.xl96
	{mso-number-format:"\@";
	vertical-align:middle;
	border-top:1.0pt solid windowtext;
	border-right:1.0pt solid windowtext;
	border-bottom:.5pt solid windowtext;
	border-left:.5pt solid windowtext;
	background:#FFF2CC;
	mso-pattern:black none;}
.xl97
	{mso-number-format:0;
	vertical-align:middle;
	border-top:.5pt solid windowtext;
	border-right:.5pt solid windowtext;
	border-bottom:.5pt solid windowtext;
	border-left:1.0pt solid windowtext;
	background:#FFF2CC;
	mso-pattern:black none;}
.xl98
	{mso-number-format:"\@";
	vertical-align:middle;
	border-top:.5pt solid windowtext;
	border-right:1.0pt solid windowtext;
	border-bottom:.5pt solid windowtext;
	border-left:.5pt solid windowtext;
	background:#FFF2CC;
	mso-pattern:black none;}
.xl99
	{mso-number-format:0;
	vertical-align:middle;
	border-top:.5pt solid windowtext;
	border-right:.5pt solid windowtext;
	border-bottom:1.0pt solid windowtext;
	border-left:1.0pt solid windowtext;
	background:#FFF2CC;
	mso-pattern:black none;}
.xl100
	{mso-number-format:"\@";
	vertical-align:middle;
	border-top:.5pt solid windowtext;
	border-right:.5pt solid windowtext;
	border-bottom:1.0pt solid windowtext;
	border-left:.5pt solid windowtext;
	background:#FFF2CC;
	mso-pattern:black none;}
.xl101
	{mso-number-format:"\@";
	vertical-align:middle;
	border-top:.5pt solid windowtext;
	border-right:1.0pt solid windowtext;
	border-bottom:1.0pt solid windowtext;
	border-left:.5pt solid windowtext;
	background:#FFF2CC;
	mso-pattern:black none;}
.xl102
	{font-style:italic;
	mso-number-format:"\@";
	vertical-align:middle;
	border:.5pt solid windowtext;
	background:#E2EFDA;
	mso-pattern:black none;}
.xl103
	{font-style:italic;
	mso-number-format:"\@";
	vertical-align:middle;
	border-top:.5pt solid windowtext;
	border-right:1.0pt solid windowtext;
	border-bottom:.5pt solid windowtext;
	border-left:.5pt solid windowtext;
	background:#E2EFDA;
	mso-pattern:black none;}
-->
</style>
</head>

<body link="#0563C1" vlink="#954F72">


1 | POST | /user |   |  
-- | -- | -- | -- | --
  |   |   |   |  
  | PUT |   |   |  
  |   |   |   |  
  | GET |   |   |  
  |   |   |   |  
  | DELETE |   |   |  
  |   |   |   |  
2 | POST | /animal |   |  
  |   |   |   |  
  | PUT |   |   |  
  |   |   |   |  
  | GET |   |   |  
  |   |   |   |  
  | DELETE |   |   |  
  |   |   |   |  
3 | POST | /shelter |   |  
  |   |   | id | Уникальный   идентификатор
  |   |   | name | Наименование
  |   |   | type | Тип животных (кошки,   собаки…)
  |   |   | contacts | Контакты
  |   |   | media_type | Тип файла схемы   размещения
  |   |   | rules | Правила
  |   |   | location_scheme | Схема размещения   (проезда)
  |   |   |   |  
  | POST | /shelter/location{shelterId} |   |  
  |   |   | location_scheme | Схема размещения   (проезда)
  | PUT | /shelter{shelterId} |   |  
  |   |   | id | Уникальный   идентификатор
  |   |   | name | Наименование
  |   |   | type | Тип животных (кошки,   собаки…)
  |   |   | contacts | Контакты
  |   |   | media_type | Тип файла схемы   размещения
  |   |   | rules | Правила
  |   |   | location_scheme | Схема размещения   (проезда)
  |   |   |   |  
  | GET | /shelter{shelterId} |   |  
  |   |   |   |  
  | GET | /shelter |   |  
  |   |   |   |  
  | DELETE | /shelter{shelterId} |   |  
  |   |   |   |  
4 | POST | /volunteer |   |  
  |   |   |   |  
  | PUT |   |   |  
  |   |   |   |  
  | GET |   |   |  
  |   |   |   |  
  | DELETE |   |   |  
  |   |   |   |  



</body>

</html>
