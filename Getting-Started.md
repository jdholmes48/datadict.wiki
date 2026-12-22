# Getting Started

> 🚧 **datadict is not on Maven Central yet.** The first release, 0.1.0, is in progress. Until then, build it from source and install it into your local Maven repository. This page will switch to Maven Central coordinates when 0.1.0 ships.

## Requirements

- Java 21 or newer
- Maven 3.9 or newer
- A project using Spring Data MongoDB

## 1. Build and install datadict locally

```bash
git clone https://github.com/jdholmes48/datadict.git
cd datadict
./mvnw install
```

This puts `0.1.0-SNAPSHOT` versions of the modules into `~/.m2/repository`, where your project can find them.

## 2. Add datadict to your project

datadict runs as an **annotation processor**: it generates the dictionary while your code compiles. Add the processor and the MongoDB dialect to the compiler plugin's processor path, and the optional annotations as a normal dependency.

```xml
<properties>
  <datadict.version>0.1.0-SNAPSHOT</datadict.version>
</properties>

<dependencies>
  <!-- Optional: @DataField and @DataEntity for extra metadata -->
  <dependency>
    <groupId>io.github.jdholmes48</groupId>
    <artifactId>datadict-annotations</artifactId>
    <version>${datadict.version}</version>
    <scope>provided</scope>
  </dependency>
</dependencies>

<build>
  <plugins>
    <plugin>
      <groupId>org.apache.maven.plugins</groupId>
      <artifactId>maven-compiler-plugin</artifactId>
      <configuration>
        <annotationProcessorPaths>
          <path>
            <groupId>io.github.jdholmes48</groupId>
            <artifactId>datadict-processor</artifactId>
            <version>${datadict.version}</version>
          </path>
          <path>
            <groupId>io.github.jdholmes48</groupId>
            <artifactId>datadict-dialect-mongo</artifactId>
            <version>${datadict.version}</version>
          </path>
        </annotationProcessorPaths>
      </configuration>
    </plugin>
  </plugins>
</build>
```

> **Already using other annotation processors** (Lombok, MapStruct, the Spring Boot configuration processor)? Once you set `annotationProcessorPaths`, the compiler only runs the processors listed there, so add those to the list as well.

## 3. Document your entities

datadict works with the annotations you already have. Javadoc becomes the description:

```java
/** A customer order from checkout through delivery. */
@Document("orders")
public class Order {

  @Id
  private String id;

  /** Order number shown to customers and support. */
  @Indexed(unique = true)
  @Pattern(regexp = "^ORD-\\d{8}$")
  private String orderNumber;

  /** Where the order ships. */
  private Address shippingAddress;

  /** Order total in minor currency units. */
  @PositiveOrZero
  private long totalCents;
}
```

Add `@DataField` where Javadoc isn't enough, for example to mark personal data or give an example value:

```java
public class Address {

  /** Postal or ZIP code. */
  @DataField(pii = true, example = "10001")
  @Field("zip")
  private String postalCode;
}
```

Use obviously fake example values. The build fails if an example looks like a real email address, phone number or ID number.

## 4. Build and find the dictionary

```bash
./mvnw compile
```

The dictionary is written to:

```
target/classes/META-INF/datadict/data-dictionary.json
```

It is packaged inside your JAR, where the Spring Boot starter (coming in 0.1.0) will find it and serve it.

## Next steps

- [[Annotations]]: everything `@DataField` and `@DataEntity` can do
- [[Architecture]]: how the processor and dialects work
- [[Security]]: what the starter will expose and how it's protected

Something not working? Open an [issue](https://github.com/jdholmes48/datadict/issues).