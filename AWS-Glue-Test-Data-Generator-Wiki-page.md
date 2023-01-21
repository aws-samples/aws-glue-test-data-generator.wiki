## AWS Glue Test Data Generator
The AWS Glue Test Data Generator provides a configurable framework for Relational Test Data Generation using AWS Glue Pyspark Jobs. The required test data description is fully configurable through a YAML configuration file. 

The Test Data Generation Framework currently supports the following types:

* **Unique Key Generator**

  This generator produces formatted unique values that can be used as partition key. you can specify a prefix to and the number of leading zeros if required.

* **Child Key Generator**

  This generator produces a child key referencing the primary key. This is useful in generating multi-level hierarchical data. you can specify the number of levels and how many nodes you want to generate per level.

* **String Data Generator**

  This generator produces String data type with various mechanisms:

   * **Random Strings**: you can specify the number of characters and the type of generated characters: numeric, alphabetic or alphanumeric values. This can be used for generating random serial numbers, ordinal data, codes, identity numbers, .. etc.

  * **Strings from a Dictionary**: you can provide a dictionary of words to pick up randomly by the generator. This can be used to generate categorical columns with predefined set of values such as order status, product types, marital status, gender,..etc/

  * **Strings from a Pattern**: you can provide generic pattern for your string data. This can be used to generate fake emails, formatted phone numbers, comments, address like data, …etc.

* **Integer Data Generator** 

  This generator produces random integer data from a specified range.

* **Float/Double Data Generator** 

  This generator produces random float/double data from an expression. This can be used to generate float values such as salary, temperature, profit, statistical data,.. etc

* **Date Data Generator**

  This generator produces random dates generator from a configurable date range.

* **Close Date Data Generator**

  This generator produces random from a configurable start date column and a range. This can be used to generate dates of specific intervals such as a support ticket close date, deceased date, expiration date,… etc

## Solution Architecture

![image](https://user-images.githubusercontent.com/17237690/213769977-766f98bb-f074-4e24-ab4f-64d800de990a.png)

## Deployment

1. Clone the GitHub repository in your local development environment 
2. Set the environment variable AWS_ACCOUNT to the AWS account id where you intend to deploy the Test Data Generator
3. use aws configure to configure the AWS CLI with the access key to the AWS account
4. if the account is not CDK bootstrapped, you need to run the following command:

  `cdk bootstrap`

5. open a terminal in the workspace path and run the following CDK command to deploy the solution

  `$<workspace-path>/AWSGluePysparkTDG> cdk deploy`

## Configuration

### Configuration File

The Test Data Generator is configured through the YAML file `TDG_configuration_file.yml` found in the artefacts bucket at the following path:

`s3://tdg-artefacts-<account-id>/tgd_glue_job/Config/TDG_configuration_file.yml`

### Configuration Parameters

* **number_of_generated_records**: Number of desired generated records 
* **attributes_list**: Descriptor of the generated record fields/columns. You can configure the following data types:
   * **Unique Key Generator**

> **ColumnName**: _Column name_

> **Generator**: **key_generator**

> **DataDescriptor**:
>       
>>  **Prefix**: _(optional) prefix to the key generated values_
>
>>  **LeadingZeros**: (_optional) number of digits formatting the key values. Key values are prefixed by leading zeros to generated a fixed number of digits_

   * **Child Key Generator**

> **ColumnName**: _Column name_

> **Generator**: **child_key_generator**

> **DataDescriptor**:
>      
>>  **Prefix**: _prefix should match the parent key prefix_
>
>>  **LeadingZeros**: _should match the parent key LeadingZero_
>
>>  **ChildCountPerSublevel**: a list of number of nodes per hierarchy sub-levels. For example, the following list describes three levels of hierarchy with level 1 has 10 nodes, level 2 has 100 nodes and level 3 has 1000 nodes. 
>
>>        - 10
>>        - 100
>>        - 1000
>

   * **String Data Generator**
>**Strings from a Dictionary**

> **ColumnName**: _Column name_

> **Generator**: **string_generator**

> **DataDescriptor**:
>     
      Values:
        - Elecotronic Part
        - Mechnical Part
        - Spare Part
        - Harness
        - Accessory
>**Strings from a Pattern**

> **ColumnName**: _Column name_

> **Generator**: **string_generator**

> **DataDescriptor**:
>  
      Pattern: "Contact Details: Email: #^X8#__#^N2#@#^A4#.#^A3# Phone: #^N8"

   **Random Strings**

> **ColumnName**: _Column name_

> **Generator**: **string_generator**

> **DataDescriptor**:
>  
      Random: 'True'
      NumChar: 16

   * **Integer Data Generator** 

> **ColumnName**: _Column name_

> **Generator**: **integer_generator**

> **DataDescriptor**:
>  
      Range: 0,1000

   * **Float/Double Data Generator** 

> **ColumnName**: _Column name_

> **Generator**: **float_generator**

> **DataDescriptor**:
>  
      Expression: rand(42) * 3000

   * **Date Data Generator**

> **ColumnName**: _Column name_

> **Generator**: **date_generator**

> **DataDescriptor**:
>  
      StartDate: 01/02/2001
      EndDate: 01/03/2003

   * **Close Date Data Generator**

> **ColumnName**: _Column name_

> **Generator**: **close_date_generator**

> **DataDescriptor**:
>  
      StartDateColumnName: open_date
      CloseDateRangeInDays: 20

## Security

See [CONTRIBUTING](CONTRIBUTING.md#security-issue-notifications) for more information.

## License

This library is licensed under the MIT-0 License. See the LICENSE file.

