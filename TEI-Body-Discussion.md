### TEI Body Discussion

As previously noted, this TEI encoding project made use of elements such as  ````<persName>````, ````<placeName>````, ````<orgName>````, and ````<date>````. 

 ````<persName>````, which can be found within the <person> element in the index, is used to indicate a proper name, however, this can be seen in multiple forms such as: 

                <person xml:id="sede">
                    <persName>Sophye Edelestein</persName>
                    <persName>Mrs. J. Edelstein</persName>
                    <persName>Mrs. Jacob Edelstein</persName>
                    <note type="desc">Sophye Edelstein was the Sunday School teacher at Temple Beth
                        Israel and Temple Emanuel for many years and was involved in the Temple
                        Emanuel Sisterhood and Hadassah.</note>
                </person>

XML IDs and refs allow for these name variations to be more easily kept track of, and are also utilized in the    ````<placeName>```` and ````<orgName>```` elements. 

 <placeName>, as it name suggests, refers to the name of a place though sometimes the name is not always flat out stated. See below for an example: 

                <place xml:id="tema">
                    <placeName>Temple</placeName>
                    <placeName>Temple Emanuel</placeName>
                    <idno type="URI">https://temple-emanuel.com</idno>
                </place>
In this example, "Temple" is wrapped in the ````<placeName>```` element. Temple could technically refer to a number of things, but in this case, Temple is referring to Temple Emanuel. 

````<orgName>```` refers to various organizations that are discussed throughout the TEI document. Similar to the case with the ````<persName>```` element in that different organizations can appear written differently in various locations throughout the document. See below for an example: 

                <org xml:id="mvch">
                    <orgName>McAllen-Valley Chapter</orgName>
                    <orgName>McAllen-Valley Chapter of Hadassah</orgName>
                    <idno type="URI">https://temple-emanuel.com/community/hadassah/</idno>
                </org>


These elements can be found in the following path: 

<text>
<body>
<div>
<head>
<p>