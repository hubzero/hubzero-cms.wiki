# **Overview**
## Bug Fixes & Patches

The HUBzero Foundation accepts bug fixes and core patches. Submissions are reviewed by Foundation technical staff and, if accepted, they will become part of the HUBzero core distribution. When contributions are offered to the HUBzero Foundation, the copyright for the software must be reassigned to the HUBzero Foundation so that the changes can be managed as an indistinguishable part of the core distribution. The HUBzero Foundation reserves the right to reject submissions for any reason.

## Adherence to Standards

The HUBzero Foundation has established coding conventions and guidelines for developing HUBzero components. All submissions to the core must adhere to the guidelines, coding patterns, and styles laid forth in the documentation. Contributions are reviewed by the Foundation team before being incorporated into the core distribution and those that do not meet the standards may be tweaked or rewritten as needed, or may be accepted pending required changes. Any contribution known to contain security vulnerabilities may be rejected entirely.

## Hosted Hubs

All code extensions and alterations must adhere to the aforementioned coding conventions and guidelines for hubs hosted and maintained by HUBzero. Third-party extensions are allowable but must first be reviewed and accepted to ensure compatibility, functionality, and security concerns are addressed.

## Guidelines
* Be sure that the code follows the [development styles and conventions](https://hubzero.org/documentation/current/webdevs/conventions)
* Make sure it works.
* If it requires internationalization, documentation, or help to be written, be sure you've done that before submission.
* Variables, subroutines, and comments in the code should be made in English. While the talents of the worldwide community is greatly appreciated, we cannot support code that we cannot read.


### Subjective Requirements
Below are some subjective requirements that should be taken into consideration.
* **Is this feature useful?** Consider whether this feature is useful to the current or future users. If there are relatively few people for who this is useful: what other reasons are there to include this? If this feature is useful only to some, can it be made in a way that it can be switched off or easily removed, so that it's out of the way of the average user.
* **Is this feature usable by the target audience?** Consider who is the target audience? Is it user-friendly for regular users, does a content manager in an average business environment have the skills to use it? Or is this directed to system administrators?
* **What are the maintenance costs of it?** Strongly consider the time and effort spent in maintaining it.
* **Does this fit in the direction HUBzero is going?** This may be something you want to discuss on the forum with other hub owners and users, but you can also submit inquiries to the HUBzero team.
* **Is there already a similar feature?** If so: could this similar feature be adapted to suit you needs? Or does your contribution have all the features of the existing feature? And if so, is there a way to upgrade?

# **Code Guidelines**
Hubzero maintains a set of guidelines and rules for code contributions. These are aimed at creating a consistent, readable, security-minded, and maintainable codebase.

## Standards and Code Styling
Web development must adhere to the following conventions: [Developer Conventions](https://hubzero.org/documentation/current/webdevs/conventions)

## PHP CodeSniffer
You can check your code using PHP CodeSniffer. This should be available in most repositories.

On the Amazon Instance or CentOS 6.5 installations, you may install this using sudo yum install phpcs Alternatively, you may install this from source: [Code Sniffer - GitHUB](https://github.com/squizlabs/PHP_CodeSniffer). Once installed on your system you can clone the HUBzero Standards Repository from [Hubzero Standards](https://github.com/hubzero/standards). It’s recommended to install the standards outside of the hub installation directory.

To run PHPCS, you would run an incantation similar to:

`phpcs -np --standard=/home/<username>/standards/Php/ruleset.xml --ignore=*/test/*,*/assets/*,*/views/*,*/tmpl/*./path/to/code`

Where `<username>` is in your Linux username (centos, more than likely if you're on an AWS instance).
Due to the size of the hubzero-cms codebase, it is recommended that you only run the check against files you’ve modified. Each file can be specified at the end of the command, replacing (`./path/to/code`), separated by spaces.

## Suggested Workflow
Hubzero Web Developers have a couple of workflows which have developed organically over the years. In the future, we would like to use tooling to automate the development environment. Due to the complex configuration of all the hub software, starting from the VMware Image available for [download](https://hubzero.org/download). A couple of developers have gotten together to put together a CMS-only environment using Vagrant: [CMS-only Vagrant Environment](https://github.com/kevinwojo/hubzero-vagrant). Instructions for using this environment are available in the repository’s `README` file.

## Configuration
The configuration necessary for web development is outlined below. There may be some variables such as login username, file locations, and users depending on the operating system. A person familiar with a LAMP environment should be able to ascertain these variables with relative ease. In all cases configuration secrets, such as MySQL root user password and admin user password are located in `/etc/hubzero.secrets`. The Hubzero command-line utility, `hzcms`, will create this file upon installation of the HUB.

# **General Tips**

* Explore your dev environment. It’s yours! You should have your own personal development environment. Use it to explore the Hubzero platform as a whole. Most of the Hubzero code is written in PHP or Python, which can be read via a text editor.
* Don’t be afraid to “trash” your development environment. Development environments should be messy. They’re your workspace to make, break, and create cool stuff. In VMware and other virtual machine applications, creating snapshots is a convenient way to return the machine to a working state.
* Ask questions. Feel free to ask Hubzero Developers questions through support tickets or our Contributor’s channel at https: // hubzerocontributors.slack.com .
* Read the documentation. We try to do our best to keep the essentials in our documentation up-to-date. If something doesn’t seem to be working for you, let us know! We’ll help you out.
* Use Muse. Muse is the CMS’s command-line interface. There is a lot of functionality it brings to the table.
* Submit Bug Fixes. Come across an issue in core? Submit a ticket or contribute a fix ! The Hubzero codebase is extensive and there are a lot of features that need upkeep.
* Create Portable Code. Use relative paths, environment variables, and DNS entries (no IP addresses) to reference files and assets to ensure your project does not break when your code is migrated to another machine during maintenance.