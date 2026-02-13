$nomention

$onlyIf[$mentioned[1;yes]!=;❌ 使用方法：!givepoints @使用者 [數量]]

$var[target;$mentioned[1;yes]]
$var[content;$noMentionMessage] 
$textSplit[$var[content]; ]

$onlyIf[$splitText[1]!=;❌ 請輸入要給的積分數量，例如：50]

$var[amount;$replaceText[$splitText[1];,;]]

$onlyIf[$isNumber[$var[amount]]==true;❌ 數量必須是阿拉伯數字，例如：50]
$onlyIf[$var[amount]>0;❌ 數量必須大於 0]

$setUserVar[points;$sum[$getUserVar[points;$var[target]];$var[amount]];$var[target]]

$title[💰 給予積分成功]
$description[
你已經成功給 <@$var[target]> **$var[amount] 積分** ✅

💹 他現在的積分：$getUserVar[points;$var[target]]
]
