https://developer.amazon.com/docs/smapi/quick-start-alexa-skills-kit-command-line-interface.html

The first time you use ASK CLI, you must use the ask init command to initialize ASK CLI with your Amazon and AWS credentials. For more information, see init command. The ask init command prompts you to name your ASK profile, choose the AWS profile to use, and then opens a browser so you can sign in to your Amazon developer account. If you're on a computer without a browser installed, you can use the ask init --no-browser command to complete initialization. After the initialization is complete, you can use ASK CLI to create or manage your skill.

**ask new**

    Using this command you can create a new skill project from a template. The newly created skill project folder contains all the necessary files to deploy a skill, with only minimal changes. For more information, see Create a new skill project.

**ask deploy**

    Using this command inside the skill project directory will deploy your skill to your developer account. If you have your AWS credentials set up and your skill is configured to use AWS Lambda, this command will automatically deploy your skill code as well. For more information, see Deploy a skill project to the development stage.

**ask clone**

    Using this command will create a local skill project directory, then clone an existing skill from the development stage to the local directory. This command downloads all parts of the skill, including the skill manifest, interaction model, and skill code (if your skill uses AWS Lambda). After cloning, you can make changes locally, then deploy them easily using the ask deploy command. For more information, see clone command. 
***

npm install -g ask-cli

ask new --url http://skilltemplates.com/templates.json -n AWS_Reef-Pi


https://developer.amazon.com/docs/smapi/manage-credentials-with-ask-cli.html#aws-credentials


https://www.npmjs.com/package/alexa-skill-local
