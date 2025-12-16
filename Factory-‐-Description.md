# Static/Instance factory description: *.wbp-factory.xml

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

## Tags

### <method>
```xml
<method name="createLabel" factory="true/false">
```
Describes the method with the given name, parameters (see below) and flag «factory» that specifies if this method is a factory.

### <parameter>
```xml
<parameter>
```

See description for <parameter> in *.wbp-component.xml

### <description>
```xml
<description>Creates a label as a part of the form.</description>
```
The description text to use for palette entry (may be overridden in it).

### <name>
```xml
<name>Some name for palette entry.</name>
```
The name to use for palette entry (may be overridden in it). If name is not specified, then the signature of the method is used.

You can also specify descriptions for factory methods directly in source:
```xml
public final class StaticFactory {
	/**
	* @wbp.factory
	* @wbp.factory.parameter.source text "new JButton"
	* @wbp.factory.parameter.property text text
	*/
	public static JButton createButton(String text, Icon icon) {
		return new JButton(text, icon);
	}
	/**
	* @wbp.factory
	* @wbp.factory.parameters.noBinding
	*/
	public static JTextField createTextField(int columns) {
		return new JTextField(10);
	}
}
```

## Tags Source for Factory

### @wbp.factory
Specifies if method is a factory method.

If this tag is used on a class, then all methods of this class are considered as factories.

Designer will automatically exclude methods that return «null» (such as setters) and getters, i.e. methods that starts with «set» and have no parameters.

### @wbp.factory.parameter.source parameterName expressionSource
Sets the default source for parameter. This source will also be used when adding component using this factory method. If no such source is specified, the default value for this type will be used – zero for numerics and «null» for objects.

### @wbp.factory.parameter.property parameterName propertyTitle

Specifies that the parameter with given name is bound to some component property. This is useful for example if you want to set the text of a button directly in a factory method, without additional setText() invocation.

### @wbp.factory.parameters.noBinding
Specifies that Designer should not bind parameters to properties by names.

Usually parameters are bound to corresponding properties, but if there are many methods and parameters, it is tedious to describe each binding. Instead, you can just name the parameters with the same name as the title of the components property. For example, if you name the parameter «text», it will be bound to a property with title «text». Note that title is used, not id of the property (because id is a complex string).

One special name of parameter is reserved for SWT support, parameter with name «parent» is considered as parent parameter (i.e. in same way if it would be marked as parent in *.wbp-factory.xml).

## Other Source Tags

### @wbp.parser.entryPoint
```java
/**
 * @wbp.parser.entryPoint
 */
public void someMethod(Composite parent) {
	Composite composite = new Composite(parent, SWT.NONE);
}
```
If you want to edit a GUI in a standalone class, which is not a subclass of a known component, such as Swing JPanel or SWT Composite, then you should tell WindowBuilder which method to use as the entry point for execution flow. In this case WindowBuilder will not look in the constructor and superclass, it will design only this specific method.

### @wbp.parser.preferredRoot
```java
mainPanel = new JPanel(); // @wbp.parser.preferredRoot
```
Specifies that marked component should be used as root component, even when there are other possible roots, may be with bigger hierarchy (by default WindowBuilder chooses root component with biggest hierarchy).

### @wbp.parser.constructor
If «this» component has only one constructor, then Designer will select it as entry point for execution flow. If «this» container has several constructors and one of them marked with this tag, then it will be used. If no tag and container has a default constructor (without parameters), then it will be used implicitly. If all constructors are non-default, error will be generated.

### @wbp.eval.method.parameter parameterName expressionSource
```java
  /**",
  * @wbp.eval.method.parameter _int 1 + 2
  * @wbp.eval.method.parameter _true true
  * @wbp.eval.method.parameter _false false
  * @wbp.eval.method.parameter _string "ab" + "c"
  * @wbp.eval.method.parameter _null null
  */
  public Test(int _int, boolean _true, boolean _false, String _string, Object _null) {
    super(_int, _true, _false, _string, _null);
  }
```
If the constructor, (or other entry method), has a parameter whose value is used for creating some component or as part of some property (method invocation or field assignment), then Designer requires hint about value that will be passed with this parameter. This tag can be used to specify any statically evaluable expression.

### @wbp.eval.method.return parameterName
```java
  public int root() {
    return instancePublicMethod(5);
  }
  /**
   * @wbp.eval.method.return value
   */
  public int instancePublicMethod(int value) {
    return 2 * value;
  }
```
Sometimes code may use some instance methods declared in the same class. Designer can not evaluate these methods (at least in current implementation), so it requires some hint. In our experience, the value of one of the parameters (usually even single parameter) is enough.

### @wbp.gwt.Request
```java
public interface MyService extends RemoteService {
  /** @wbp.gwt.Request */
  int getValue() throws Exception;
}
```
GWT specific tag for RemoteService interface method that specifies that `com.google.gwt.http.client.Request` should be returned from «async» of this method.

### @wbp.nls.resourceBundle test.messages
```java
/**
 * @wbp.nls.resourceBundle test.messages
 */
 private static final ResourceBundle m_bundle = MyResourceBundleFactory.getMainBundle();
```
JavaDoc tag that tells the parser where to find the resource files.