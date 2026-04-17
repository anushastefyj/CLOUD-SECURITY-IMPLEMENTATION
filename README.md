## CLOUD-SECURITY-IMPLEMENTATION ##

COMPANY: CODTECH IT SOLUTION

NAME: ANUSHA STEFY J

INTERN ID: CTIS8125

DOMAIN: CLOUD COMPUTING

DURATION: 8 WEEKS

MENTOR: NEELA SANTHOSH

I implemented IAM policies, secure storage, and data encryption on the Amazon Web Services platform to improve the security of cloud resources and protect sensitive data from unauthorized access. In this task, I worked mainly with AWS Identity and Access Management and Amazon S3 to create a secure cloud storage environment. Cloud security is one of the most important parts of cloud computing because organizations store large amounts of valuable data online. Without proper security controls, cloud resources can be exposed to unauthorized users, data leaks, and accidental misuse. This project helped me understand how security services in AWS can be used together to protect both users and data in a practical environment.

The first step of the project was creating an IAM user with restricted permissions. IAM helps control who can access cloud resources and what actions they can perform. I created a new IAM user and attached the AmazonS3ReadOnlyAccess policy, which allows the user to view and download files from the storage bucket but prevents deleting or modifying resources. This helped me understand the concept of least privilege, where users are given only the permissions required for their tasks. This principle is widely used in real-world companies to reduce security risks because users should never have more permissions than necessary. For example, an employee who only needs to view reports should not have permission to delete critical business files. By implementing this policy, I learned how identity-based security can protect cloud resources from internal and external threats.

After configuring IAM, I created a secure storage bucket in Amazon S3. Amazon S3 is a cloud storage service that stores files in the form of objects inside buckets. While creating the bucket, I enabled the Block Public Access option so that no one from the internet can access the stored files without authorization. This security setting is important because it prevents accidental exposure of confidential data. Many organizations use S3 to store customer documents, backup files, application data, and business records, so securing storage is essential. If public access is not blocked, sensitive information could become visible online. By enabling this feature, I ensured that the storage bucket remained private and accessible only to authorized users.

To protect stored files further, I enabled server-side encryption for the bucket. Server-side encryption automatically encrypts files when they are uploaded into the storage bucket. For this project, I used SSE-S3, where Amazon S3 manages the encryption keys automatically. This means even if someone gains physical access to the storage infrastructure, the data remains unreadable without proper authorization. Encryption is a major security practice used by healthcare systems, banks, educational institutions, and business organizations to protect confidential information. It ensures that data remains protected while stored in the cloud. This part of the project showed me how encryption can strengthen cloud security without making storage management difficult.

To verify the setup, I uploaded a sample file into the S3 bucket and checked its properties. In the file properties section, the encryption type showed Server-side encryption with Amazon S3 managed keys (SSE-S3). This confirmed that the uploaded data was stored securely in encrypted form. I also verified that the IAM user could only read the files and could not perform unauthorized actions, proving that the security policy was functioning correctly. Testing the configuration helped me understand the importance of validating security settings after implementation. In real-world environments, security controls must always be tested to ensure they work as expected before production deployment.

Through this project, I learned how cloud security can be improved using access control, secure storage, and encryption. I understood that IAM policies help control user access, while secure storage settings protect files from public exposure. I also learned that encryption plays a major role in protecting data at rest in cloud environments. These security measures are commonly used in enterprise cloud systems to maintain privacy, compliance, and trust. The project helped me connect theoretical knowledge with practical implementation in a cloud platform.

This practical implementation gave me hands-on experience in securing cloud resources and improved my understanding of real-world cloud security practices. It also increased my confidence in configuring security services in AWS for protecting organizational data. Most importantly, it showed me how security must be considered as a core part of cloud infrastructure rather than an optional feature. This project strengthened my knowledge of cloud computing security and demonstrated how AWS services can be used to build a safer and more reliable cloud environment.

## OUTPUT ##

<img width="1919" height="982" alt="IAM" src="https://github.com/user-attachments/assets/0bab3e07-7386-4bd8-86e3-db78ee8eee61" />

<img width="1919" height="865" alt="BUCKETS" src="https://github.com/user-attachments/assets/acff9f98-d952-4415-b430-2d8a0c6aa9f6" />

<img width="1918" height="866" alt="file upload" src="https://github.com/user-attachments/assets/482e4baf-0a46-4021-94d5-ce8ff825dee0" />

<img width="1919" height="868" alt="Anusha-secure" src="https://github.com/user-attachments/assets/da118f84-1887-4227-a806-13ed81c575f9" />

<img width="1919" height="748" alt="serverside encryption" src="https://github.com/user-attachments/assets/eafd02de-4439-4e25-80a5-27a38505df56" />

<img width="1919" height="868" alt="Block public access" src="https://github.com/user-attachments/assets/a2c5f6d2-8e62-4864-821b-06e1f11a445b" />






