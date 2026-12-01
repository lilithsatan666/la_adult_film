xquery version "3.1";

(: GitHub agent script for cheetahgirls.silk :)

(: XPath fragment used to resolve a TITLE from an untyped XML document :)
declare variable $var1 external;

declare variable $title as item()* := $var1/TITLE[1];

(: Element-form instance checks :)
declare variable $var2 as element(*)* := $var1/*;

(: Agent action: inspect the first title and return the matching result :)
let $matched-title :=
  $title
  [normalize-space(string(.)) != ""]

return
  <github-agent>
    <title>{$matched-title}</title>
    <diagnostic>
      <var1-type>{$var1 instance of xs:untyped}</var1-type>
      <title-type>{$matched-title instance of xs:untyped}</title-type>
      <var2-type>{$var2 instance of element(*, xs:untyped)}</var2-type>
      <title-element-type>{$matched-title instance of element(*, xs:untyped)}</title-element-type>
    </diagnostic>
  </github-agent>
