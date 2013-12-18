Watir supports all (or most) HTML elements from [HTML Standard page](http://www.whatwg.org/specs/web-apps/current-work/multipage/section-index.html#elements-1).

The below table summarizes some of the more common element types and locators.

<table> 
  <tbody> 
    <tr> 
      <th> Watir method </th> 
      <th> HTML tag </th> 
      <th> :class </th> 
      <th> :css </th> 
      <th> :for </th> 
      <th> :href </th> 
      <th> :id </th> 
      <th> :index </th> 
      <th> :name </th> 
      <th> :src </th> 
      <th> :text </th> 
      <th> :value </th> 
      <th> :xpath </th> </tr> 
    <tr> 
      <td> button </td> 
      <td> &lt;button&gt; &lt;input type="button"&gt; &lt;input type="image"&gt; &lt;input type="reset"&gt; &lt;input type="submit"&gt; </td> 
      <td>**Yes**</td> 
      <td>&nbsp;</td> 
      <td> No </td> 
      <td> No </td> 
      <td> **Yes**</td> 
      <td> **Yes**</td> 
      <td> **Yes**</td> 
      <td> **Yes**</td> 
      <td> **Yes**</td> 
      <td> **Yes**</td> 
      <td> **Yes**</td> </tr> 
    <tr> 
      <td> checkbox </td> 
      <td> &lt;input type="checkbox"&gt; </td> 
      <td> **Yes** </td> 
      <td>&nbsp;</td> 
      <td> No </td> 
      <td> No </td> 
      <td> **Yes** </td> 
      <td> **Yes** </td> 
      <td> **Yes** </td> 
      <td> No </td> 
      <td> **Yes** </td> 
      <td> **Yes** </td> 
      <td> **Yes** </td> </tr> 
    <tr> 
      <td> div </td> 
      <td> &lt;div&gt; </td> 
      <td> **Yes** </td> 
      <td>&nbsp;</td> 
      <td> No </td> 
      <td> No </td> 
      <td> **Yes** </td> 
      <td> **Yes** </td> 
      <td> **Yes** </td> 
      <td> No </td> 
      <td> **Yes** </td> 
      <td> No </td> 
      <td> **Yes** </td> </tr> 
    <tr> 
      <td> file_field </td> 
      <td> &lt;input type="file"&gt; </td> 
      <td> **Yes** </td> 
      <td>&nbsp;</td> 
      <td> No </td> 
      <td> No </td> 
      <td> **Yes** </td> 
      <td> **Yes** </td> 
      <td> **Yes** </td> 
      <td> No </td> 
      <td> No </td> 
      <td> **Yes** </td> 
      <td> **Yes** </td> </tr> 
    <tr> 
      <td> frame </td> 
      <td> &lt;frame&gt; &lt;iframe&gt; </td> 
      <td> No </td> 
      <td>&nbsp;</td> 
      <td> No </td> 
      <td> No </td> 
      <td> **Yes** </td> 
      <td> **Yes** </td> 
      <td> **Yes** </td> 
      <td> **Yes** </td> 
      <td> **Yes** </td> 
      <td> No </td> 
      <td> No </td> </tr> 
    <tr> 
      <td> h1 h2 h3 h4 h5 h6 </td> 
      <td> &lt;h1&gt; &lt;h2&gt; &lt;h3&gt; &lt;h4&gt; &lt;h5&gt; &lt;h6&gt; </td> 
      <td> **Yes** </td> 
      <td>&nbsp;</td> 
      <td> No </td> 
      <td> No </td> 
      <td> **Yes** </td> 
      <td> **Yes** </td> 
      <td> **Yes** </td> 
      <td> No </td> 
      <td> **Yes** </td> 
      <td> No </td> 
      <td> **Yes** </td> </tr> 
    <tr> 
      <td> hidden </td> 
      <td> &lt;input type="hidden"&gt; </td> 
      <td> **Yes** </td> 
      <td>&nbsp;</td> 
      <td> No </td> 
      <td> No </td> 
      <td> **Yes** </td> 
      <td> **Yes** </td> 
      <td> **Yes** </td> 
      <td> No </td> 
      <td> **Yes** </td> 
      <td> **Yes** </td> 
      <td> **Yes** </td> </tr> 
    <tr> 
      <td> image </td> 
      <td> &lt;img&gt; </td> 
      <td> **Yes** </td> 
      <td>&nbsp;</td> 
      <td> **Yes** </td> 
      <td> No </td> 
      <td> **Yes** </td> 
      <td> **Yes** </td> 
      <td> **Yes** </td> 
      <td> **Yes** </td> 
      <td> **Yes** </td> 
      <td> **Yes** </td> 
      <td> **Yes** </td> </tr> 
    <tr> 
      <td> label </td> 
      <td> &lt;label&gt; </td> 
      <td> **Yes** </td> 
      <td>&nbsp;</td> 
      <td> No </td> 
      <td> No </td> 
      <td> **Yes** </td> 
      <td> **Yes** </td> 
      <td> **Yes** </td> 
      <td> No </td> 
      <td> **Yes** </td> 
      <td> No </td> 
      <td> **Yes** </td> </tr> 
    <tr> 
      <td> li </td> 
      <td> &lt;li&gt; </td> 
      <td> **Yes** </td> 
      <td>&nbsp;</td> 
      <td> No </td> 
      <td> No </td> 
      <td> **Yes** </td> 
      <td> **Yes** </td> 
      <td> **Yes** </td> 
      <td> No </td> 
      <td> **Yes** </td> 
      <td> No </td> 
      <td> **Yes** </td> </tr> 
    <tr> 
      <td> link </td> 
      <td> &lt;a&gt; </td> 
      <td> **Yes** </td> 
      <td>&nbsp;</td> 
      <td> No </td> 
      <td> **Yes** </td> 
      <td> **Yes** </td> 
      <td> **Yes** </td> 
      <td> **Yes** </td> 
      <td> No </td> 
      <td> **Yes** </td> 
      <td> No </td> 
      <td> **Yes** </td> </tr> 
    <tr> 
      <td> p </td> 
      <td> &lt;p&gt; </td> 
      <td> **Yes** </td> 
      <td>&nbsp;</td> 
      <td> No </td> 
      <td> No </td> 
      <td> **Yes** </td> 
      <td> **Yes** </td> 
      <td> **Yes** </td> 
      <td> No </td> 
      <td> **Yes** </td> 
      <td> No </td> 
      <td> **Yes** </td> </tr> 
    <tr> 
      <td> radio </td> 
      <td> &lt;input type="radio"&gt; </td> 
      <td> **Yes** </td> 
      <td>&nbsp;</td> 
      <td> No </td> 
      <td> No </td> 
      <td> **Yes** </td> 
      <td> **Yes** </td> 
      <td> **Yes** </td> 
      <td> No </td> 
      <td> **Yes** </td> 
      <td> **Yes** </td> 
      <td> **Yes** </td> </tr> 
    <tr> 
      <td> select_list </td> 
      <td> &lt;select&gt; </td> 
      <td> **Yes** </td> 
      <td>&nbsp;</td> 
      <td> No </td> 
      <td> No </td> 
      <td> **Yes** </td> 
      <td> **Yes** </td> 
      <td> **Yes** </td> 
      <td> No </td> 
      <td> **Yes** </td> 
      <td> **Yes** </td> 
      <td> **Yes** </td> </tr> 
    <tr> 
      <td> span </td> 
      <td> &lt;span&gt; </td> 
      <td> **Yes** </td> 
      <td>&nbsp;</td> 
      <td> No </td> 
      <td> No </td> 
      <td> **Yes** </td> 
      <td> **Yes** </td> 
      <td> **Yes** </td> 
      <td> No </td> 
      <td> **Yes** </td> 
      <td> No </td> 
      <td> **Yes** </td> </tr> 
    <tr> 
      <td> table </td> 
      <td> &lt;table&gt; </td> 
      <td> **Yes** </td> 
      <td>&nbsp;</td> 
      <td> No </td> 
      <td> No </td> 
      <td> **Yes** </td> 
      <td> **Yes** </td> 
      <td> **Yes** </td> 
      <td> No </td> 
      <td> **Yes** </td> 
      <td> No </td> 
      <td> **Yes** </td> </tr> 
    <tr> 
      <td> td </td> 
      <td> &lt;td&gt; </td> 
      <td> **Yes** </td> 
      <td>&nbsp;</td> 
      <td> No </td> 
      <td> No </td> 
      <td> **Yes** </td> 
      <td> **Yes** </td> 
      <td> **Yes** </td> 
      <td> No </td> 
      <td> **Yes** </td> 
      <td> No </td> 
      <td> **Yes** </td> </tr> 
    <tr> 
      <td> tr </td> 
      <td> &lt;tr&gt; </td> 
      <td> **Yes** </td> 
      <td>&nbsp;</td> 
      <td> No </td> 
      <td> No </td> 
      <td> **Yes** </td> 
      <td> **Yes** </td> 
      <td> **Yes** </td> 
      <td> No </td> 
      <td> **Yes** </td> 
      <td> No </td> 
      <td> **Yes** </td> </tr> 
    <tr> 
      <td> text_field </td> 
      <td> &lt;input type="password"&gt; &lt;input type="text"&gt; &lt;textarea&gt; </td> 
      <td> **Yes** </td> 
      <td>&nbsp;</td> 
      <td> No </td> 
      <td> No </td> 
      <td> **Yes** </td> 
      <td> **Yes** </td> 
      <td> **Yes** </td> 
      <td> No </td> 
      <td> **Yes** </td> 
      <td> **Yes** </td> 
      <td> **Yes** </td> </tr> 
    <tr> 
      <td> ul </td> 
      <td> &lt;ul&gt; </td> 
      <td> **Yes** </td> 
      <td>&nbsp;</td> 
      <td> No </td> 
      <td> No </td> 
      <td> **Yes** </td> 
      <td> **Yes** </td> 
      <td> **Yes** </td> 
      <td> No </td> 
      <td> **Yes** </td> 
      <td> No </td> 
      <td> **Yes** </td> </tr> </tbody></table> 