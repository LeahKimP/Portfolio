The Conditional Content feature can be used to display different subject lines depending on the value of a contact field. 
![Figure 1. Upgrade Coordinator architecture and data flow](/github%20image%20test.png)
**Example**
Custom contact field ‘Language’.
The subject line will display differently based on the value of the field Language.

**How it works**
You can use Custom HTML campaign type builder to build the condition content code.

Add the content/text you would like displayed.

Remove the <br /> tags

**Advanced**
Add: 
%ELSE% {content}
%/IF% %/IF% %/IF% %/IF%
to display {content} if the value of the field does not match any of the specified values.

Here’s an example:
%IF $LANGUAGE == 'en'% New collection!
%ELSE% %IF $LANGUAGE == 'da'% Ny kollektion!
%ELSE% %IF $LANGUAGE == 'fr'% Nouvelle collection!
%ELSE% %IF $LANGUAGE == 'de'% Neue Kollektion!
%ELSE% New collection!
%/IF% %/IF% %/IF% %/IF%

**Tips and Tricks**
Field declaration ${field} would be the same as the personalisation tag 
Field values are case sensitive
‘ is not the same as '

See this help article on conditional content - [Use Conditional Content](https://help.activecampaign.com/hc/en-us/articles/220358207-Conditional-Content)
See the guide to conditional content - [A Guide to Conditional Content - ActiveCampaign](https://www.activecampaign.com/learn/guides/a-guide-to-conditional-content/)
See the guide on 3 ways to use conditional content in your emails - [3 Ways to Use Conditional Content in Your Emails - ActiveCampaign](https://www.activecampaign.com/learn/guides/3-ways-to-use-conditional-content-in-your-emails/)
