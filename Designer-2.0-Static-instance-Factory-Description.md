# Static/instance factory description: *.wbp-factory.xml

```xml
<?xml version='1.0' encoding='UTF-8'?>
<factory>
	<method name='createButton_xmlDesc' factory='true'>
		<parameter type='java.lang.String' property='setText(java.lang.String)'/>
	</method>
	<method name='createButton2' factory='true'>
		<parameter type='java.lang.String'/>
		<parameter type='java.lang.String'/>
		<parameter type='java.lang.String' defaultSource='"222"'/>
		<parameter type='java.lang.String'/>
	</method>
	<method name='createButton_factoryFalseOverride' factory='true'>
		<parameter type='java.lang.String' property='setText(java.lang.String)'/>
	</method>
</factory>
```

```xml
<?xml version='1.0' encoding='UTF-8'?>
<factory>
	<method name="createLabel">
		<parameter type="org.eclipse.swt.widgets.Composite" parent="true"/>
		<parameter type="java.lang.String" defaultSource="&quot;New Label&quot;" property="property.setter: setText(java.lang.String)"/>
		<parameter type="int" defaultSource="org.eclipse.swt.SWT.NONE">
			<editor id="style">
				<parameter name="class">org.eclipse.swt.SWT</parameter>
				<parameter name="set">BORDER SEPARATOR WRAP</parameter>
				<parameter name="select0">dir VERTICAL HORIZONTAL VERTICAL</parameter>
				<parameter name="select1">shadow SHADOW_OUT SHADOW_IN SHADOW_OUT SHADOW_NONE</parameter>
				<parameter name="select2">align LEFT LEFT CENTER RIGHT</parameter>
			</editor>
		</parameter>
		<description>Creates a label as a part of the form.</description>
		<name>Some name for palette entry.</name>
	</method>
</factory>
```