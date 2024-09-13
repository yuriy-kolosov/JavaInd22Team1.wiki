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

### Telegram Bot API

<html xmlns:v="urn:schemas-microsoft-com:vml"
xmlns:o="urn:schemas-microsoft-com:office:office"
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
.font0
	{color:black;
	font-size:11.0pt;
	font-weight:400;
	font-style:normal;
	text-decoration:none;
	font-family:Calibri, sans-serif;
	mso-font-charset:204;}
.font5
	{color:black;
	font-size:11.0pt;
	font-weight:700;
	font-style:normal;
	text-decoration:none;
	font-family:Calibri, sans-serif;
	mso-font-charset:204;}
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
	{font-style:italic;
	mso-number-format:"\@";
	vertical-align:middle;}
.xl64
	{mso-number-format:"\@";
	vertical-align:middle;}
.xl65
	{mso-number-format:"\@";
	vertical-align:middle;
	border:.5pt solid windowtext;
	white-space:normal;}
.xl66
	{mso-number-format:"\@";
	text-align:center;
	vertical-align:middle;}
.xl67
	{font-style:italic;
	mso-number-format:"\@";
	text-align:center;
	vertical-align:middle;
	border:.5pt solid windowtext;
	white-space:normal;}
.xl68
	{mso-number-format:"\@";
	vertical-align:middle;
	border-top:1.0pt solid windowtext;
	border-right:.5pt solid windowtext;
	border-bottom:.5pt solid windowtext;
	border-left:.5pt solid windowtext;
	white-space:normal;}
.xl69
	{font-style:italic;
	mso-number-format:"\@";
	vertical-align:middle;
	border-top:.5pt solid windowtext;
	border-right:1.0pt solid windowtext;
	border-bottom:.5pt solid windowtext;
	border-left:.5pt solid windowtext;
	white-space:normal;}
.xl70
	{mso-number-format:"\@";
	vertical-align:middle;
	border-top:.5pt solid windowtext;
	border-right:.5pt solid windowtext;
	border-bottom:1.0pt solid windowtext;
	border-left:.5pt solid windowtext;
	white-space:normal;}
.xl71
	{font-style:italic;
	mso-number-format:"\@";
	vertical-align:middle;
	border-top:.5pt solid windowtext;
	border-right:1.0pt solid windowtext;
	border-bottom:1.0pt solid windowtext;
	border-left:.5pt solid windowtext;
	white-space:normal;}
.xl72
	{mso-number-format:"\@";
	vertical-align:middle;
	border-top:1.0pt solid windowtext;
	border-right:.5pt solid windowtext;
	border-bottom:.5pt solid windowtext;
	border-left:.5pt solid windowtext;
	background:#DDEBF7;
	mso-pattern:black none;
	white-space:normal;}
.xl73
	{font-style:italic;
	mso-number-format:"\@";
	vertical-align:middle;
	border-top:.5pt solid windowtext;
	border-right:1.0pt solid windowtext;
	border-bottom:1.0pt solid windowtext;
	border-left:.5pt solid windowtext;
	background:#DDEBF7;
	mso-pattern:black none;
	white-space:normal;}
.xl74
	{font-style:italic;
	mso-number-format:"\@";
	vertical-align:middle;
	border-top:.5pt solid windowtext;
	border-right:1.0pt solid windowtext;
	border-bottom:.5pt solid windowtext;
	border-left:.5pt solid windowtext;
	background:#DDEBF7;
	mso-pattern:black none;
	white-space:normal;}
.xl75
	{color:#203764;
	font-style:italic;
	mso-number-format:"\@";
	vertical-align:middle;
	border-top:.5pt solid windowtext;
	border-right:1.0pt solid windowtext;
	border-bottom:.5pt solid windowtext;
	border-left:.5pt solid windowtext;
	background:#DDEBF7;
	mso-pattern:black none;
	white-space:normal;}
.xl76
	{color:#203764;
	font-style:italic;
	mso-number-format:"\@";
	vertical-align:middle;
	border:.5pt solid windowtext;
	background:#DDEBF7;
	mso-pattern:black none;
	white-space:normal;}
.xl77
	{font-style:italic;
	mso-number-format:"\@";
	text-align:center;
	vertical-align:middle;
	border-top:1.0pt solid windowtext;
	border-right:.5pt solid windowtext;
	border-bottom:.5pt solid windowtext;
	border-left:.5pt solid windowtext;
	white-space:normal;}
.xl78
	{color:#203764;
	font-weight:700;
	mso-number-format:"\@";
	vertical-align:middle;
	border:.5pt solid windowtext;
	white-space:normal;}
.xl79
	{color:#203764;
	font-weight:700;
	font-style:italic;
	mso-number-format:"\@";
	text-align:center;
	vertical-align:middle;
	border:.5pt solid windowtext;
	white-space:normal;}
.xl80
	{font-style:italic;
	mso-number-format:"\@";
	text-align:center;
	vertical-align:middle;
	border-top:1.0pt solid windowtext;
	border-right:.5pt solid windowtext;
	border-bottom:.5pt solid windowtext;
	border-left:.5pt solid windowtext;
	background:#DDEBF7;
	mso-pattern:black none;
	white-space:normal;}
.xl81
	{color:windowtext;
	font-weight:700;
	mso-number-format:"\@";
	vertical-align:middle;
	border:.5pt solid windowtext;
	background:#DDEBF7;
	mso-pattern:black none;
	white-space:normal;}
.xl82
	{color:windowtext;
	font-weight:700;
	mso-number-format:"\@";
	vertical-align:middle;
	border-top:.5pt solid windowtext;
	border-right:.5pt solid windowtext;
	border-bottom:1.0pt solid windowtext;
	border-left:.5pt solid windowtext;
	background:#DDEBF7;
	mso-pattern:black none;
	white-space:normal;}
.xl83
	{color:#222B35;
	font-weight:700;
	mso-number-format:"\@";
	vertical-align:middle;
	border-top:1.0pt solid windowtext;
	border-right:.5pt solid windowtext;
	border-bottom:.5pt solid windowtext;
	border-left:.5pt solid windowtext;
	white-space:normal;}
.xl84
	{color:#222B35;
	font-weight:700;
	mso-number-format:"\@";
	vertical-align:middle;
	border:.5pt solid windowtext;
	white-space:normal;}
.xl85
	{font-weight:700;
	mso-number-format:"\@";
	text-align:center;
	vertical-align:middle;
	border-top:.5pt solid windowtext;
	border-right:.5pt solid windowtext;
	border-bottom:1.0pt solid windowtext;
	border-left:.5pt solid windowtext;
	white-space:normal;}
.xl86
	{mso-number-format:"Short Date";
	text-align:center;
	vertical-align:middle;
	border-top:.5pt solid windowtext;
	border-right:.5pt solid windowtext;
	border-bottom:1.0pt solid windowtext;
	border-left:.5pt solid windowtext;
	white-space:normal;}
.xl87
	{color:#203764;
	font-style:italic;
	mso-number-format:"\@";
	vertical-align:middle;
	border-top:none;
	border-right:.5pt solid windowtext;
	border-bottom:.5pt solid windowtext;
	border-left:.5pt solid windowtext;
	background:#DDEBF7;
	mso-pattern:black none;
	white-space:normal;}
.xl88
	{color:#203764;
	mso-number-format:"\@";
	vertical-align:middle;
	border-top:none;
	border-right:.5pt solid windowtext;
	border-bottom:.5pt solid windowtext;
	border-left:.5pt solid windowtext;
	background:#DDEBF7;
	mso-pattern:black none;
	white-space:normal;}
.xl89
	{color:#203764;
	font-style:italic;
	mso-number-format:"\@";
	vertical-align:middle;
	border-top:none;
	border-right:1.0pt solid windowtext;
	border-bottom:.5pt solid windowtext;
	border-left:.5pt solid windowtext;
	background:#DDEBF7;
	mso-pattern:black none;
	white-space:normal;}
.xl90
	{color:#222B35;
	font-weight:700;
	mso-number-format:"\@";
	vertical-align:middle;
	border-top:1.0pt solid windowtext;
	border-right:.5pt solid windowtext;
	border-bottom:.5pt solid windowtext;
	border-left:.5pt solid windowtext;
	background:#DDEBF7;
	mso-pattern:black none;
	white-space:normal;}
.xl91
	{color:#222B35;
	font-weight:700;
	mso-number-format:"\@";
	vertical-align:middle;
	border-top:.5pt solid windowtext;
	border-right:.5pt solid windowtext;
	border-bottom:1.0pt solid windowtext;
	border-left:.5pt solid windowtext;
	background:#DDEBF7;
	mso-pattern:black none;
	white-space:normal;}
.xl92
	{mso-number-format:"\@";
	text-align:left;
	vertical-align:middle;
	border-top:.5pt solid windowtext;
	border-right:1.0pt solid windowtext;
	border-bottom:1.0pt solid windowtext;
	border-left:.5pt solid windowtext;
	white-space:normal;}
.xl93
	{color:#203764;
	font-weight:700;
	mso-number-format:"\@";
	vertical-align:middle;
	border-top:none;
	border-right:.5pt solid windowtext;
	border-bottom:.5pt solid windowtext;
	border-left:.5pt solid windowtext;
	white-space:normal;}
.xl94
	{color:#203764;
	font-weight:700;
	font-style:italic;
	mso-number-format:"\@";
	text-align:center;
	vertical-align:middle;
	border-top:none;
	border-right:.5pt solid windowtext;
	border-bottom:.5pt solid windowtext;
	border-left:.5pt solid windowtext;
	white-space:normal;}
.xl95
	{color:#203764;
	font-style:italic;
	mso-number-format:"\@";
	vertical-align:middle;
	border-top:.5pt solid windowtext;
	border-right:.5pt solid windowtext;
	border-bottom:1.0pt solid windowtext;
	border-left:.5pt solid windowtext;
	background:#DDEBF7;
	mso-pattern:black none;
	white-space:normal;}
.xl96
	{color:#203764;
	font-style:italic;
	mso-number-format:"\@";
	vertical-align:middle;
	border-top:.5pt solid windowtext;
	border-right:1.0pt solid windowtext;
	border-bottom:1.0pt solid windowtext;
	border-left:.5pt solid windowtext;
	background:#DDEBF7;
	mso-pattern:black none;
	white-space:normal;}
.xl97
	{color:#203764;
	font-weight:700;
	mso-number-format:"\@";
	vertical-align:middle;
	border:.5pt solid windowtext;
	background:white;
	mso-pattern:black none;
	white-space:normal;}
.xl98
	{color:#222B35;
	font-weight:700;
	mso-number-format:"\@";
	vertical-align:middle;
	border:.5pt solid windowtext;
	background:#DDEBF7;
	mso-pattern:black none;
	white-space:normal;}
.xl99
	{color:windowtext;
	font-weight:700;
	mso-number-format:"\@";
	vertical-align:middle;
	border:.5pt solid windowtext;
	white-space:normal;}
.xl100
	{color:windowtext;
	font-weight:700;
	mso-number-format:"\@";
	vertical-align:middle;
	border-top:none;
	border-right:.5pt solid windowtext;
	border-bottom:.5pt solid windowtext;
	border-left:.5pt solid windowtext;
	background:#DDEBF7;
	mso-pattern:black none;
	white-space:normal;}
.xl101
	{color:#C00000;
	font-weight:700;
	mso-number-format:"\@";
	vertical-align:middle;
	border:.5pt solid windowtext;
	background:#DDEBF7;
	mso-pattern:black none;
	white-space:normal;}
.xl102
	{mso-number-format:"\@";
	vertical-align:middle;
	border:.5pt solid windowtext;
	background:#DDEBF7;
	mso-pattern:black none;
	white-space:normal;}
.xl103
	{font-style:italic;
	mso-number-format:"\@";
	text-align:center;
	vertical-align:middle;
	border:.5pt solid windowtext;
	background:#DDEBF7;
	mso-pattern:black none;
	white-space:normal;}
.xl104
	{color:#203764;
	font-weight:700;
	mso-number-format:"\@";
	text-align:center;
	vertical-align:middle;
	border-top:1.0pt solid windowtext;
	border-right:.5pt solid windowtext;
	border-bottom:none;
	border-left:1.0pt solid windowtext;
	background:#DDEBF7;
	mso-pattern:black none;}
.xl105
	{text-align:center;
	vertical-align:middle;
	border-top:none;
	border-right:.5pt solid windowtext;
	border-bottom:none;
	border-left:1.0pt solid windowtext;}
.xl106
	{text-align:center;
	vertical-align:middle;
	border-top:none;
	border-right:.5pt solid windowtext;
	border-bottom:1.0pt solid windowtext;
	border-left:1.0pt solid windowtext;}
.xl107
	{color:#203764;
	mso-number-format:"\@";
	text-align:center;
	vertical-align:middle;
	border-top:1.0pt solid windowtext;
	border-right:.5pt solid windowtext;
	border-bottom:none;
	border-left:.5pt solid windowtext;
	background:#DDEBF7;
	mso-pattern:black none;
	white-space:normal;}
.xl108
	{text-align:center;
	vertical-align:middle;
	border-top:none;
	border-right:.5pt solid windowtext;
	border-bottom:none;
	border-left:.5pt solid windowtext;
	white-space:normal;}
.xl109
	{text-align:center;
	vertical-align:middle;
	border-top:none;
	border-right:.5pt solid windowtext;
	border-bottom:1.0pt solid windowtext;
	border-left:.5pt solid windowtext;
	white-space:normal;}
.xl110
	{color:#203764;
	mso-number-format:"\@";
	vertical-align:middle;
	border-top:1.0pt solid windowtext;
	border-right:none;
	border-bottom:none;
	border-left:.5pt solid windowtext;
	white-space:normal;}
.xl111
	{vertical-align:middle;
	border-top:1.0pt solid windowtext;
	border-right:.5pt solid windowtext;
	border-bottom:none;
	border-left:none;
	white-space:normal;}
.xl112
	{vertical-align:middle;
	border-top:none;
	border-right:none;
	border-bottom:none;
	border-left:.5pt solid windowtext;
	white-space:normal;}
.xl113
	{vertical-align:middle;
	border-top:none;
	border-right:.5pt solid windowtext;
	border-bottom:none;
	border-left:none;
	white-space:normal;}
.xl114
	{vertical-align:middle;
	border-top:none;
	border-right:none;
	border-bottom:1.0pt solid windowtext;
	border-left:.5pt solid windowtext;
	white-space:normal;}
.xl115
	{vertical-align:middle;
	border-top:none;
	border-right:.5pt solid windowtext;
	border-bottom:1.0pt solid windowtext;
	border-left:none;
	white-space:normal;}
.xl116
	{font-weight:700;
	mso-number-format:"\@";
	text-align:center;
	vertical-align:middle;
	border-top:1.0pt solid windowtext;
	border-right:none;
	border-bottom:.5pt solid windowtext;
	border-left:1.0pt solid windowtext;}
.xl117
	{vertical-align:middle;
	border-top:1.0pt solid windowtext;
	border-right:none;
	border-bottom:.5pt solid windowtext;
	border-left:none;}
.xl118
	{vertical-align:middle;
	border-top:1.0pt solid windowtext;
	border-right:1.0pt solid windowtext;
	border-bottom:.5pt solid windowtext;
	border-left:none;}
.xl119
	{mso-number-format:"\@";
	text-align:right;
	vertical-align:middle;
	border-top:.5pt solid windowtext;
	border-right:none;
	border-bottom:1.0pt solid windowtext;
	border-left:1.0pt solid windowtext;}
.xl120
	{text-align:right;
	vertical-align:middle;
	border-top:.5pt solid windowtext;
	border-right:none;
	border-bottom:1.0pt solid windowtext;
	border-left:none;}
.xl121
	{text-align:right;
	vertical-align:middle;
	border-top:.5pt solid windowtext;
	border-right:.5pt solid windowtext;
	border-bottom:1.0pt solid windowtext;
	border-left:none;}
.xl122
	{font-size:10.0pt;
	font-weight:700;
	mso-number-format:"\@";
	text-align:center;
	vertical-align:middle;
	border-top:1.0pt solid windowtext;
	border-right:.5pt solid windowtext;
	border-bottom:none;
	border-left:1.0pt solid windowtext;
	white-space:normal;}
.xl123
	{font-size:10.0pt;
	font-weight:700;
	text-align:center;
	vertical-align:middle;
	border-top:none;
	border-right:.5pt solid windowtext;
	border-bottom:1.0pt solid windowtext;
	border-left:1.0pt solid windowtext;
	white-space:normal;}
.xl124
	{font-weight:700;
	mso-number-format:"\@";
	text-align:center;
	vertical-align:middle;
	border-top:1.0pt solid windowtext;
	border-right:.5pt solid windowtext;
	border-bottom:none;
	border-left:.5pt solid windowtext;
	white-space:normal;}
.xl125
	{font-weight:700;
	text-align:center;
	vertical-align:middle;
	border-top:none;
	border-right:.5pt solid windowtext;
	border-bottom:1.0pt solid windowtext;
	border-left:.5pt solid windowtext;
	white-space:normal;}
.xl126
	{font-weight:700;
	mso-number-format:"\@";
	text-align:center;
	vertical-align:middle;
	border-top:1.0pt solid windowtext;
	border-right:.5pt solid windowtext;
	border-bottom:.5pt solid windowtext;
	border-left:.5pt solid windowtext;
	white-space:normal;}
.xl127
	{font-weight:700;
	text-align:center;
	vertical-align:middle;
	border-top:1.0pt solid windowtext;
	border-right:.5pt solid windowtext;
	border-bottom:.5pt solid windowtext;
	border-left:.5pt solid windowtext;
	white-space:normal;}
.xl128
	{font-weight:700;
	text-align:center;
	vertical-align:middle;
	border-top:.5pt solid windowtext;
	border-right:.5pt solid windowtext;
	border-bottom:1.0pt solid windowtext;
	border-left:.5pt solid windowtext;
	white-space:normal;}
.xl129
	{font-weight:700;
	mso-number-format:"\@";
	text-align:center;
	vertical-align:middle;
	border-top:1.0pt solid windowtext;
	border-right:1.0pt solid windowtext;
	border-bottom:.5pt solid windowtext;
	border-left:.5pt solid windowtext;
	white-space:normal;}
.xl130
	{font-weight:700;
	text-align:center;
	vertical-align:middle;
	border-top:.5pt solid windowtext;
	border-right:1.0pt solid windowtext;
	border-bottom:1.0pt solid windowtext;
	border-left:.5pt solid windowtext;
	white-space:normal;}
.xl131
	{color:#203764;
	mso-number-format:"\@";
	vertical-align:middle;
	border-top:.5pt solid windowtext;
	border-right:.5pt solid windowtext;
	border-bottom:none;
	border-left:.5pt solid windowtext;
	background:#DDEBF7;
	mso-pattern:black none;
	white-space:normal;}
.xl132
	{vertical-align:middle;
	border-top:none;
	border-right:.5pt solid windowtext;
	border-bottom:1.0pt solid windowtext;
	border-left:.5pt solid windowtext;
	white-space:normal;}
.xl133
	{font-weight:700;
	mso-number-format:"\@";
	text-align:center;
	vertical-align:middle;
	border-top:1.0pt solid windowtext;
	border-right:.5pt solid windowtext;
	border-bottom:.5pt solid windowtext;
	border-left:1.0pt solid windowtext;}
.xl134
	{text-align:center;
	vertical-align:middle;
	border-top:1.0pt solid windowtext;
	border-right:.5pt solid windowtext;
	border-bottom:.5pt solid windowtext;
	border-left:.5pt solid windowtext;}
.xl135
	{text-align:center;
	vertical-align:middle;
	border-top:.5pt solid windowtext;
	border-right:.5pt solid windowtext;
	border-bottom:.5pt solid windowtext;
	border-left:1.0pt solid windowtext;}
.xl136
	{text-align:center;
	vertical-align:middle;
	border:.5pt solid windowtext;}
.xl137
	{text-align:center;
	vertical-align:middle;
	border-top:.5pt solid windowtext;
	border-right:.5pt solid windowtext;
	border-bottom:1.0pt solid windowtext;
	border-left:1.0pt solid windowtext;}
.xl138
	{text-align:center;
	vertical-align:middle;
	border-top:.5pt solid windowtext;
	border-right:.5pt solid windowtext;
	border-bottom:1.0pt solid windowtext;
	border-left:.5pt solid windowtext;}
.xl139
	{vertical-align:middle;
	border-top:1.0pt solid windowtext;
	border-right:.5pt solid windowtext;
	border-bottom:.5pt solid windowtext;
	border-left:.5pt solid windowtext;
	white-space:normal;}
.xl140
	{vertical-align:middle;
	border-top:1.0pt solid windowtext;
	border-right:1.0pt solid windowtext;
	border-bottom:.5pt solid windowtext;
	border-left:.5pt solid windowtext;
	white-space:normal;}
.xl141
	{vertical-align:middle;
	border:.5pt solid windowtext;
	white-space:normal;}
.xl142
	{vertical-align:middle;
	border-top:.5pt solid windowtext;
	border-right:1.0pt solid windowtext;
	border-bottom:.5pt solid windowtext;
	border-left:.5pt solid windowtext;
	white-space:normal;}
.xl143
	{mso-number-format:"\@";
	vertical-align:middle;
	border-top:.5pt solid windowtext;
	border-right:.5pt solid windowtext;
	border-bottom:1.0pt solid windowtext;
	border-left:.5pt solid windowtext;
	background:#DDEBF7;
	mso-pattern:black none;
	white-space:normal;}
.xl144
	{vertical-align:middle;
	border-top:.5pt solid windowtext;
	border-right:.5pt solid windowtext;
	border-bottom:1.0pt solid windowtext;
	border-left:.5pt solid windowtext;
	background:#DDEBF7;
	mso-pattern:black none;
	white-space:normal;}
.xl145
	{vertical-align:middle;
	border-top:.5pt solid windowtext;
	border-right:1.0pt solid windowtext;
	border-bottom:1.0pt solid windowtext;
	border-left:.5pt solid windowtext;
	background:#DDEBF7;
	mso-pattern:black none;
	white-space:normal;}
.xl146
	{font-weight:700;
	mso-number-format:"\@";
	text-align:center;
	vertical-align:middle;
	border-top:1.0pt solid windowtext;
	border-right:.5pt solid windowtext;
	border-bottom:none;
	border-left:1.0pt solid windowtext;}
.xl147
	{font-weight:700;
	text-align:center;
	vertical-align:middle;
	border-top:none;
	border-right:.5pt solid windowtext;
	border-bottom:none;
	border-left:1.0pt solid windowtext;}
.xl148
	{font-weight:700;
	text-align:center;
	vertical-align:middle;
	border-top:none;
	border-right:.5pt solid windowtext;
	border-bottom:1.0pt solid windowtext;
	border-left:1.0pt solid windowtext;}
.xl149
	{mso-number-format:"\@";
	text-align:center;
	vertical-align:middle;
	border-top:1.0pt solid windowtext;
	border-right:.5pt solid windowtext;
	border-bottom:none;
	border-left:.5pt solid windowtext;
	white-space:normal;}
.xl150
	{mso-number-format:"\@";
	vertical-align:middle;
	border-top:.5pt solid windowtext;
	border-right:none;
	border-bottom:none;
	border-left:.5pt solid windowtext;
	white-space:normal;}
.xl151
	{vertical-align:middle;
	border-top:.5pt solid windowtext;
	border-right:none;
	border-bottom:none;
	border-left:none;
	white-space:normal;}
.xl152
	{vertical-align:middle;
	border-top:.5pt solid windowtext;
	border-right:.5pt solid windowtext;
	border-bottom:none;
	border-left:none;
	white-space:normal;}
.xl153
	{vertical-align:middle;
	white-space:normal;}
.xl154
	{vertical-align:middle;
	border-top:none;
	border-right:none;
	border-bottom:1.0pt solid windowtext;
	border-left:none;
	white-space:normal;}
.xl155
	{mso-number-format:"\@";
	vertical-align:middle;
	border-top:1.0pt solid windowtext;
	border-right:none;
	border-bottom:none;
	border-left:.5pt solid windowtext;
	white-space:normal;}
.xl156
	{vertical-align:middle;
	border-top:1.0pt solid windowtext;
	border-right:none;
	border-bottom:none;
	border-left:none;
	white-space:normal;}
.xl157
	{vertical-align:middle;
	border-top:1.0pt solid windowtext;
	border-right:1.0pt solid windowtext;
	border-bottom:none;
	border-left:none;
	white-space:normal;}
.xl158
	{vertical-align:middle;
	border-top:none;
	border-right:1.0pt solid windowtext;
	border-bottom:none;
	border-left:none;
	white-space:normal;}
.xl159
	{vertical-align:middle;
	border-top:none;
	border-right:none;
	border-bottom:.5pt solid windowtext;
	border-left:.5pt solid windowtext;
	white-space:normal;}
.xl160
	{vertical-align:middle;
	border-top:none;
	border-right:none;
	border-bottom:.5pt solid windowtext;
	border-left:none;
	white-space:normal;}
.xl161
	{vertical-align:middle;
	border-top:none;
	border-right:1.0pt solid windowtext;
	border-bottom:.5pt solid windowtext;
	border-left:none;
	white-space:normal;}
.xl162
	{font-weight:700;
	mso-number-format:"\@";
	text-align:center;
	vertical-align:middle;
	border-top:1.0pt solid windowtext;
	border-right:.5pt solid windowtext;
	border-bottom:none;
	border-left:1.0pt solid windowtext;
	background:#DDEBF7;
	mso-pattern:black none;}
.xl163
	{mso-number-format:"\@";
	text-align:center;
	vertical-align:middle;
	border-top:1.0pt solid windowtext;
	border-right:.5pt solid windowtext;
	border-bottom:none;
	border-left:.5pt solid windowtext;
	background:#DDEBF7;
	mso-pattern:black none;
	white-space:normal;}
.xl164
	{color:#C00000;
	font-weight:700;
	mso-number-format:"\@";
	vertical-align:middle;
	border-top:.5pt solid windowtext;
	border-right:none;
	border-bottom:none;
	border-left:.5pt solid windowtext;
	white-space:normal;}
.xl165
	{color:#203764;
	font-weight:700;
	mso-number-format:"\@";
	vertical-align:middle;
	border-top:1.0pt solid windowtext;
	border-right:none;
	border-bottom:none;
	border-left:.5pt solid windowtext;
	white-space:normal;}
.xl166
	{color:#203764;
	font-weight:700;
	mso-number-format:"\@";
	text-align:center;
	vertical-align:middle;
	border-top:1.0pt solid windowtext;
	border-right:.5pt solid windowtext;
	border-bottom:none;
	border-left:1.0pt solid windowtext;}
.xl167
	{color:#203764;
	font-weight:700;
	mso-number-format:"\@";
	text-align:center;
	vertical-align:middle;
	border-top:1.0pt solid windowtext;
	border-right:.5pt solid windowtext;
	border-bottom:none;
	border-left:.5pt solid windowtext;
	white-space:normal;}
.xl168
	{vertical-align:middle;
	border-top:.5pt solid windowtext;
	border-right:none;
	border-bottom:none;
	border-left:.5pt solid windowtext;
	white-space:normal;}
.xl169
	{text-align:center;
	vertical-align:middle;
	border-top:.5pt solid windowtext;
	border-right:.5pt solid windowtext;
	border-bottom:1.0pt solid windowtext;
	border-left:.5pt solid windowtext;
	background:white;
	mso-pattern:black none;
	white-space:normal;}
.xl170
	{color:#203764;
	font-weight:700;
	mso-number-format:"\@";
	vertical-align:middle;
	border-top:.5pt solid windowtext;
	border-right:.5pt solid windowtext;
	border-bottom:1.0pt solid windowtext;
	border-left:.5pt solid windowtext;
	white-space:normal;}
.xl171
	{color:#203764;
	font-style:italic;
	mso-number-format:"\@";
	vertical-align:middle;
	border-top:.5pt solid windowtext;
	border-right:1.0pt solid windowtext;
	border-bottom:1.0pt solid windowtext;
	border-left:.5pt solid windowtext;
	white-space:normal;}
.xl172
	{color:#203764;
	mso-number-format:"\@";
	vertical-align:middle;
	border-top:.5pt solid windowtext;
	border-right:.5pt solid windowtext;
	border-bottom:none;
	border-left:.5pt solid windowtext;
	white-space:normal;}
.xl173
	{color:#203764;
	font-style:italic;
	mso-number-format:"\@";
	vertical-align:middle;
	border-top:.5pt solid windowtext;
	border-right:1.0pt solid windowtext;
	border-bottom:.5pt solid windowtext;
	border-left:.5pt solid windowtext;
	white-space:normal;}
.xl174
	{color:#203764;
	vertical-align:middle;
	border-top:none;
	border-right:.5pt solid windowtext;
	border-bottom:none;
	border-left:.5pt solid windowtext;
	white-space:normal;}
.xl175
	{color:#203764;
	vertical-align:middle;
	border-top:none;
	border-right:.5pt solid windowtext;
	border-bottom:1.0pt solid windowtext;
	border-left:.5pt solid windowtext;
	white-space:normal;}
.xl176
	{color:#203764;
	vertical-align:middle;
	border-top:.5pt solid windowtext;
	border-right:.5pt solid windowtext;
	border-bottom:none;
	border-left:.5pt solid windowtext;
	background:#DDEBF7;
	mso-pattern:black none;
	white-space:normal;}
.xl177
	{color:#203764;
	vertical-align:middle;
	border-top:none;
	border-right:.5pt solid windowtext;
	border-bottom:none;
	border-left:.5pt solid windowtext;
	background:#DDEBF7;
	mso-pattern:black none;
	white-space:normal;}
.xl178
	{color:#203764;
	vertical-align:middle;
	border-top:none;
	border-right:.5pt solid windowtext;
	border-bottom:.5pt solid windowtext;
	border-left:.5pt solid windowtext;
	background:#DDEBF7;
	mso-pattern:black none;
	white-space:normal;}
.xl179
	{color:#203764;
	vertical-align:middle;
	border-top:none;
	border-right:.5pt solid windowtext;
	border-bottom:1.0pt solid windowtext;
	border-left:.5pt solid windowtext;
	background:#DDEBF7;
	mso-pattern:black none;
	white-space:normal;}
.xl180
	{color:#222B35;
	font-weight:700;
	mso-number-format:"\@";
	vertical-align:middle;
	border-top:.5pt solid windowtext;
	border-right:.5pt solid windowtext;
	border-bottom:1.0pt solid windowtext;
	border-left:.5pt solid windowtext;
	background:white;
	mso-pattern:black none;
	white-space:normal;}
-->
</style>
</head>

<body link="#0563C1" vlink="#954F72">


Animal Shelter Telegram Bot API
--
Release | #1.05 | 12.09.2024 | Animal Shelter JI22 Team1 project
№№ пп | Информационный блок | Команда   для ввода клиентом     запрашиваемых БОТОМ данных | Ответная реакция бота **) | Команда   для вызова бота и получения     запрашиваемых КЛИЕНТОМ данных | Ответная реакция бота
Формат команды *) | Вводимые   данные | Формат   команды *) | Условие,   учитываемое ботом при ответе     (если есть)
0 | Общий |   |   | /start | Вызов бота | Общее   приветствие
  | /help | Любое обращение | Общая   информация о приюте
  | /volunteer | Волонтер   с Вами свяжется
1 | Диалог с новым клиентом | /firstname | Имя клиента   ***) | Принято |  
/surname | Отчество | Принято
/lastname | Фамилия   ***) | Принято
/client_contacts | Номер   телефона ***) | Принято
/identity | Данные   удостоверения личности ***) | Принято
/petaddress | Адрес   планируемого места содержания животного ***) | Принято
/wishes | Комментарий   (пожелания и т.п. - инфо для волонтера) | Принято
  | /shelter_rules | Первичное знакомство:     клиент получает информацию по двум типам приютов (для собак и для кошек) | Общие   сведения о приюте (правила)
/address | Адреса   приютов: 1) приют для собак (type = dogs); 2) приют для кошек (type = cats)
/location | Схемы   проезда к приютам:  1) приют для собак   (type = dogs); 2) приют для кошек (type = cats)
/schedule | Расписание   работы приютов: 1) приют для собак (type = dogs); 2) приют для кошек (type =   cats)
/shelter_contacts | Контакты   приютов для собак и кошек (охрана, парковка), правила оформления пропуска
/health_and_safety | Рекомендации   по технике безопасности (общие правила на территории всех приютв)
2 | Диалог с потенциальным клиентом | /client_contacts | Номер   телефона | Принято |  
/dog ***) | Желаемый   тип питомца: собака | Принято
/cat ***) | Желаемый   тип питомца: кошка | Принято
  | /entry | Обращение потенциального усыновителя:     данное меню команд предлагается при выборе питомца | Ответное   приветствие потенциальному клиенту (как взять животное)
/documents | Список   документов для усыновления
/transportation | Список   рекомендаций по транспортировке животного
/pet_house | Список   рекомендаций по обустройству дома для взрослого животного
/invalid_pet_house | Список   рекомендаций по обустройству дома для животного с ограниченными возможностями
/waiver_list | Список   возможных причин отказа в усыновлении животного
/dogs | Дополнительно предлагается при выборе собаки | Список   собак для усыновления
/dog_rules | Правила   знакомства с животным (собака)
/puppy_house | Список   рекомендаций по обустройству дома для щенка
/dog_handler | Советы   кинолога по первичному обращению с собакой
/dog_handler_list | Список   проверенных кинологов
/cats | Дополнительно предлагается при выборе кошки | Список   кошек для усыновления
/cat_rules | Правила   знакомства с животным(кошка)
3 | Диалог с усыновителем | /dailyreport | Ежедневный   отчет (текст и фото) | Принято |  
/dailyreporttext | Ежедневный   отчет (только текст) | Принято
/dailyreportfoto | Ежедневный   отчет (только фото) | Принято
  | /start | Назначен/идет   испытательный срок, замечаний нет | Приветствие   усыновителю
/start | Претензия   в ходе испытательного срока | Предупреждение   о плохом отчете
/start | Решение   о дополнительном испытательном сроке | Инфо   о назначении и длительности дополнительного испытательного срока
/start | Испытательный   срок успешно пройден | Поздравление   с окончанием испытательного срока
/start | Испытательный   срок не пройден | Уведомление   непрошедшему испытательный срок
/daily_report_form | Обращение   усыновителя | Форма   ежедневного отчета
  |   |   |   |   |   |   |  
Примечания | *) | В случае ввода клиентом некорректной команды   (ошибка в синтаксисе) бот выдает ответное сообщение об ошибке
**) | В случае ввода клиентом некорректных данных   (ошибка в формате, - например, цифра в имени или буква в номере телефона, и   т.п.) бот выдает ответное сообщение об ошибке
***) | Данные обязательны для указания клиентом,   планирующим усыновить животное



</body>

</html>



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
