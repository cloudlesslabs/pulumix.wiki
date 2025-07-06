# Welcome to the pulumix wiki! 

This wiki contains the following sections:

- [0. CORE APIs](https://github.com/cloudlesslabs/pulumix/wiki/0.-CORE-APIs): Core APIs applicable to any Cloud provider.
- [A. AWS](https://github.com/cloudlesslabs/pulumix/wiki/A.-AWS): AWS modules
- [B. GCP](https://github.com/cloudlesslabs/pulumix/wiki/B.-GCP): GCP modules
- [W. AWS LLM DOCS](https://github.com/cloudlesslabs/pulumix/wiki/W.-AWS-LLM-DOCS): Docs you can include in your project to teach LLMs how to use Pulumix
- [W. Docker](https://github.com/cloudlesslabs/pulumix/wiki/W.-Docker): Docker modules
- [X. Annexes](https://github.com/cloudlesslabs/pulumix/wiki/X.-Annexes): Pulumi related information:
	- [Common Pulumi code snippets](https://github.com/cloudlesslabs/pulumix/wiki/X.-Annexes#common-pulumi-code-snippets)
	- [NPM package.json scripts](https://github.com/cloudlesslabs/pulumix/wiki/X.-Annexes#npm-packagejson-scripts): Commonly used NPM scripts to automate Pulumi operations.
	- [Automation API](https://github.com/cloudlesslabs/pulumix/wiki/X.-Annexes#automation-api): That's the Pulumi API used to provision infrastructure on-the-fly.

# Words of advice
## Using Pulumi does not mean there is no manual work at all

The type of work you will still most likely do manually:
- Configuring and managing secrets in `AWS Secret Manager`.
- Configuring DNS in `AWS Route 53`.
- Configuring user access via `AWS SSO` in the master account.
- Configuring `AWS Systems Manager` (to enable AWS Sessions Manager).

# Other resources

- __Pulumi guide__: To learn more about Pulumi, please refer to https://gist.github.com/nicolasdao/6cdd85d94b8ee992297d351c248f4092.
- __IAM roles & policies__: Managing AWS resources almost always involves managing IAM roles and policies. For a quick recap on that topic, please refer to this document: https://gist.github.com/nicolasdao/6cdd85d94b8ee992297d351c248f4092#iam-recap.