## ```<rule>``` element

The SSH MA supports different types of rules that allow the evaluation of the state of an object and its attributes. Rules are used on [[command]] objects to determine if the command should be executed or skipped.

The ```<rule>``` element must be of one of the following types.
* [[Attribute change rule|rule-AttributeChangeRule]]
* [[Object change rule|rule-ObjectChangeRule]]
* [[Attribute presence rule|rule-AttributePresenceRule]]
* [[Single-valued attribute value rule|rule-SingleValuedAttributeValueRule]]
* [[Multi-valued attribute value rule|rule-MultiValuedAttributeValueRule]]

### Example
```xml
<rule xsi:type="sshma:rule-AttributeChangeRule" id="groupGidModified" attribute="gid" triggers="Add,Update"/>
<rule xsi:type="sshma:rule-AttributePresenceRule" id="AccountNameIsPresent" attribute="accountName" operator="IsPresent"/>
```
