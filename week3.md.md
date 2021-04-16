# 第三周筆記
```css
p
{
  color: red;
  text-align: center;
}
對所有p套用(css語法)
#para1 
{
  text-align: center;
  color: red;
}
#為對para1這id套用(唯一)
.center
{
  text-align: center;
  color: red;
}
.為對center這class套用(群組)
無->tag ex. h1 p
#->id ex. <p id="para1">
.->class ex. <h1 class="center">

p.center 
{
  text-align: center;
  color: red;
}
對p裡面的center套用
*
{
  text-align: center;
  color: blue;
}
*對所有有標記的套用
/*  */註解(css)
/!--  --/註解(html)
opacity 透明度
marging框外
padding框內
text-transform: uppercase; 全部轉大寫
text-transform: lowercase; 全部轉小寫
text-transform: capitalize;字首轉大寫
letter-spacing: 3px; 字間距離
text-shadow: 2px 2px; 陰影
/* unvisited link */
a:link {
  color: red;
}
沒拜訪過
/* visited link */
a:visited {
  color: green;
}
拜訪過
/* mouse over link */
a:hover {
  color: hotpink;
}
移上去
/* selected link */
a:active {
  color: blue;
按住
} 
<ol>有編號清單
<ul>沒編號清單
table, th, td 
{
  border: 1px solid black;
}
表格
max-wieth最大寬度
position: relative; 絕對位置
position: fixed;    相對於畫面位置
position: absolute; 相對於上一層
position: sticky; 相對於捲動畫面
div p 
{
  background-color: yellow;
}
在div裡找p
```