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

The ````<date>```` was also utilized throughout the TEI document to indicate specific dates as well as date ranges. Two examples are provided below. 

            <p>The Temple's first historian was <persName ref="#nalb">Norma Albert</persName>. Her daughter, <persName ref="#salb">Sharon Margaret Albert</persName> was
               the first baby named at <placeName ref="#tema">Temple Emanuel</placeName> on <date when="1949-10-26">October 26, 1949</date>. <persName ref="#msch">Maxine Schlader</persName> was the first
               bride married in the <placeName ref="#tema">Temple</placeName> to <persName ref="#bhor">Bernie Horwitz</persName>.</p>

            <p><persName ref="#riba">Rae Marie Ibarra</persName> served from <date notBefore="1992" notAfter="1994">1992-94</date>, followed by <persName ref="#alip">Annette Lipshitz</persName> in <date notBefore="1994" notAfter="1996">1994-1996</date>, when the
            chapter sponsored a symposium on cancer research for area doctors with an Israeli doctor facilitating.
            The chapter also held its first blood drive in conjunction with the <placeName ref="#tema">Temple</placeName>.</p>


These elements can be found in the following path: 

````<text>````
````<body>````
````<div>````
````<head>````
````<p>````