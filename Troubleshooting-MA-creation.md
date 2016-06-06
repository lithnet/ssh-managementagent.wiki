## Troubleshooting MA Creation
### Error: Unable to complete the 'connectivity' page on the MA configuration screen
*Symptom:* The following error message appears
Unable to retrieve the schema. Error: An anchor attribute defined by the extension must not be of type Reference or Boolean. A multivalued attribute defined by the extension must not be of type Boolean.

![](images/tshootma1.png)

*Cause:* An error occurred while loading the configuration file. This usually indicates a syntax error in the XML file, which was rejected during validation against the XML Schema. Ensure you are using a XSD-aware XML editor such as Visual Studio, and that the XML file and XSD files are in the same folder while being edited.
Check the event log for specific details about the error.
Example
```
The extensible extension returned an unsupported error.
 The stack trace is:
 
 "Microsoft.MetadirectoryServices.ExtensibleExtensionException: The schema could not be loaded: The 'object-class' attribute is not declared. ---> System.Xml.Schema.XmlSchemaValidationException: The 'object-class' attribute is not declared.
   at System.Xml.Schema.XNodeValidator.ValidationCallback(Object sender, ValidationEventArgs e)
   at System.Xml.Schema.XmlSchemaValidator.ValidateAttribute(String lName, String ns, XmlValueGetter attributeValueGetter, String attributeStringValue, XmlSchemaInfo schemaInfo)
   at System.Xml.Schema.XmlSchemaValidator.ValidateAttribute(String localName, String namespaceUri, String attributeValue, XmlSchemaInfo schemaInfo)
   at System.Xml.Schema.XNodeValidator.ValidateAttribute(XAttribute a)
   at System.Xml.Schema.XNodeValidator.ValidateAttributes(XElement e)
   at System.Xml.Schema.XNodeValidator.ValidateElement(XElement e)
   at System.Xml.Schema.XNodeValidator.ValidateNodes(XElement e)
   at System.Xml.Schema.XNodeValidator.ValidateElement(XElement e)
   at System.Xml.Schema.XNodeValidator.ValidateNodes(XElement e)
   at System.Xml.Schema.XNodeValidator.ValidateElement(XElement e)
   at System.Xml.Schema.XNodeValidator.ValidateNodes(XElement e)
   at System.Xml.Schema.XNodeValidator.ValidateElement(XElement e)
   at System.Xml.Schema.XNodeValidator.Validate(XObject source, XmlSchemaObject partialValidationType, Boolean addSchemaInfo)
Forefront Identity Manager 4.1.3461.0"
``` 
