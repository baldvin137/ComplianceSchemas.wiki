Compliance is now coming to all companies that provide products that contain software in the European Union, through the Cyber Resilience Act (CRA). The business risk of non-compliance will need to be managed, as the fines are significant, up to EUR 15 000 000. Therefore it is reasonable to implement an internal audit and compliance control to manage the risk. Traditional audits are often manual, which makes them costly, time consuming and only possible to execute occasionally. This is at odds with modern software development that emphasizes automation and agility when it comes to changes. One solution to this is to integrate the compliance controls into the development of the software, creating automatic controls of activities that are connected to compliance. The human decisions of what solutions to implement for specific requirements are still needed, but the control that the implementation is being followed can be automated and continuous, instantly detecting if some requirements are being violated. Compliance violations can happen e.g. if a certain test has not been executed, if an external web page has been removed or some feature is missing from the product. Continuous monitoring of compliance will make life easier for both business risk management and software development.

# What is compliance as code and continuous compliance?

Compliance work can be split into two parts: 
1. Deciding on what policies are needed for compliance. 
1. Checking that the policies decided in part 1 are followed. 

**Compliance as code** refers to compliance policies that have been expressed in code, making it possible to automatically demonstrate compliance to these policies. This can be contrasted to compliance policies being written in human-centric documents (PDF, Word, Excel, etc.) and compliance being demonstrated by a manual review. Modern software development places emphasis on automating that which is possible to automate and thus achieve continuous integration and continuous deployment (CI/CD). Manual compliance methods risk colliding with such development practices, slowing down software development. To avoid this, compliance as code has been used in IT and in software development using CI/CD practices.

**Continuous compliance** refers to using compliance as code to continuously monitor compliance. What “continuous” means will differ depending on the company, the important thing being that the frequency of compliance checks should be similar to the speed of other quality controls in the software development pipeline. This can be contrasted to manual compliance audits, which due to effort needed and scale of controls, usually means an audit once a year that will only cover selected parts with spot checks. The problem with sporadic audits is that the time from when compliance violations occur, till they get detected, can be very long. In addition to being out of compliance for a period of time, this also has negative consequences for software development, where quick feedback is preferable.

The work of deciding what the relevant company policy for compliance is still manual work as it requires people to make decisions. But once the policies have been decided upon, there is a benefit in expressing them in code (including computer readable files) to automate the monitoring of compliance.
How can it be implemented?
There are as many ways to implement compliance as code and continuous compliance as there are ways of automating tests in a CI/CD pipeline. So there is not a “one size fits all” nor a silver bullet required. Below is one example of how this can be done.

# Documenting policies in a computer readable format

When deciding policies for compliance, it is a good idea to start with a human centric format, such as a table in Word or Confluence. This is because during the development of the policies, there are usually different people with different expertise that need to discuss and agree. But once this has been achieved, the next step is to go from the human centric document format to a computer readable format. This will have two effects: a) It will be easier to automate controls. b) Ambiguities in the policies will be found when having to express them in a more exact format. 

## Example

In this hypothetical example, a company has decided to follow ETSI EN 303 645, an open standard which is the closest fit to CRA according to ENISA. First of all, the people working with the product need to review the provisions in the standard and understand how it relates to their company and their product. The result might be a table like this:

| Clause Number | Name                                       | Provision Number | Requirement Level | Implemented | Proofpoints                                 |
|---------------|--------------------------------------------|------------------|-------------------|-------------|---------------------------------------------|
| 5.1           | No universal default passwords             | 5.1-1            | M C               | Yes         | Test case for default password verified     |
|               |                                            | 5.1-2            | M C               | Yes         | Test case for default confirmed compliance      |
|               |                                            | 5.1-3            | M                 | No          | Audit indicated missing implementation      |
|               |                                            | 5.1-4            | M C               | Yes         | Test case for authentication         |
|               |                                            | 5.1-5            | M C               | Yes         | Test case for brute force  |
| 5.2           | Implement a means to manage reports of vulnerabilities | 5.2-1            | M                 | Yes         | Vulnerability policy on website  |
|               |                                            | 5.2-2            | R                 | No          | Lacked evidence of a formal policy          |
|               |                                            | 5.2-3            | R                 | No          | Document review indicated gaps              |


The next step is to express this in a computer readable format. The example below is in YAML. The data format is not important, but it is important to follow a schema.
```yaml
- clause:
      name: 5.1 No universal default passwords
      provisions:
        - provision:
            id: 5.1-1
            requirement_level: M C
            implemented: true
            mapping: https://internal.example.com/testdatabase/1234
        - provision:
            id: 5.1-2
            requirement_level: M C
            implemented: true
            mapping: https://internal.example.com/testdatabase/1234
        - provision:
            id: 5.1-3
            requirement_level: M
            implemented: false
            mapping: 
        - provision:
            id: 5.1-4
            requirement_level: M C
            implemented: true
            mapping: https://internal.example.com/testdatabase/5678
        - provision:
            id: 5.1-5
            requirement_level: M C
            implemented: true
            mapping: https://internal.example.com/testdatabase/9012
  - clause:
      name: 5.2 Implement a means to manage reports of vulnerabilities
      provisions:
        - provision:
            id: 5.2-1
            requirement_level: M
            implemented: true
            mapping: https://example.com/vulnerabilitypolicy
        - provision:
            id: 5.2-2
            requirement_level: R
            implemented: false
            mapping: 
        - provision:
            id: 5.2-3
            requirement_level: R
            implemented: false
            mapping: 
```

Note that the “Proofpoints” have been replaced with a more exact mapping, making them less vague. 

At this point we have expressed what activities or artifacts are related to the ETSI EN 303 645 conformance. We may also want to express expectations, such as how often we want the activity to be done or how we validate the artifact. This could also be done directly in the automation code, but there are some benefits to expressing them in computer readable format, similar to above. Let’s say that we expect:
Relevant test cases to be executed every month. This way we will discover if the test is not being run any more, if it has been missed for certain products, or if the test is failing and hasn’t been fixed.
The links to external websites are functioning, i.e. not broken. This way we will discover if the external company web pages that we are using as a proof point of compliance has been moved or removed.

Expressing these rules in a computer readable format could look something like this:
```yaml
 audit_rules:
  - rule:
      description: Relevant test cases to be executed every month.
      rationale: This way we will discover if the test is not being run any more, if it has been missed for certain products, or if the test is failing and hasn’t been fixed.
      expect: |
        test_case_result == "passed" AND date_of_last_test < (current_date - 32 days)
  - rule:
      description: The links to external websites are functioning, i.e. not broken.
      rationale: This way we will discover if the external company web pages that we are using as a proof point of compliance has been moved or removed.
      expect: |
        http_response_code == 200
```

Expressing rules outside the automation code itself has benefits at scale, as they become easier to review and change when there are many policies to monitor. But this is not strictly necessary. 
Automated checks of policies
The next step is to use the computer readable policies as input to automated tests that detect whether the relevant actions and artifacts are living up to the rules we have set. This is similar to many other automation tasks in a CI/CD pipeline. Therefore, there is a benefit to choosing methods and tools that are similar and/or compatible with methods and tools already used in the CI/CD pipeline. When it comes to compliance as code, it can often be an easier task to automate than product tests, as the information (i.e. policy) being checked is usually simpler and more static than the software that the policy applies to.

Example 
Continuing on the ETSI EN 303 645 example above, we now want to create automated checks of the mappings made in the policy file. A simple to implement solution is to write a specific test for each provision. The downside of this approach is that it becomes difficult to manage at scale, e.g. when there are several policies and standards to comply with. Therefore there can be a benefit to having a collector that can read a schema and collect information from different sources, such as web pages, ticket systems, test case databases, etc. and have it separated from the tests itself.



There are open source collectors available, such as Backstage.io, but the implementation effort of separating the collector from the tests is typically small compared to maintenance savings (at least at scale).
Execution and review
Once the automated checks for policies have been created, they should be implemented in the CI/CD development pipeline just as any other automated tests. The difference being that they are probably the only automated tests in the CI/CD pipeline that management and legal may find an interest in. The yearly manual review can now focus on checking that the policy is still valid and update it if needed.