
# Repository Contribution and Documentation Standards

## Purpose

This document establishes the technical documentation, repository organization, security, and development standards for the Windows Enterprise Homelab project.

The objective is to maintain a consistent, accurate, secure, and professionally organized technical knowledge base that supports continued infrastructure development, repeatable administrative procedures, and practical cybersecurity education.

These standards are intended to evolve alongside the project.

## Core Principles

All project contributions should emphasize:

- Technical accuracy.
- Consistent documentation and organization.
- Evidence-based troubleshooting.
- Repeatable administrative procedures.
- Least privilege and secure configuration.
- Controlled configuration changes.
- Functional validation and rollback.
- Protection of sensitive information.
- Continuous learning and improvement.

Documentation should explain not only what was performed, but why it was performed, what was observed, and what conclusions the available evidence supports.

## Repository Organization

### Documentation Categories

Numbered documentation directories represent major areas of infrastructure development and technical investigation.

Examples include:

| Directory | Purpose |
| --- | --- |
| docs/01-Infrastructure/ | Host configuration and foundational infrastructure |
| docs/02-ActiveDirectory/ | Directory services and identity management |
| docs/03-GroupPolicy/ | Group Policy configuration and validation |
| docs/04-ClientDeployment/ | Enterprise workstation deployment |
| docs/05-Networking/ | Network infrastructure, diagnostics, and security |

Supporting documentation that is not part of a sequential lab series uses unnumbered directories.

| Directory | Purpose |
| --- | --- |
| docs/Reference/ | Reusable technical references and diagnostic guides |
| docs/Troubleshooting/ | Operational incidents and troubleshooting case studies |
| scripts/ | PowerShell automation and administrative tooling |
| screenshots/ | Sanitized visual evidence supporting documentation |

New directories should be introduced when they serve a distinct organizational purpose.

Existing directory structures should be extended rather than duplicated unnecessarily.

### File Naming Conventions

Markdown lab documents use lowercase, hyphen-separated filenames with a two-digit numerical prefix.

Examples:

```text
01-network-infrastructure-baseline.md
02-network-connectivity-and-diagnostics.md
03-active-directory-service-discovery.md
04-network-isolation-and-firewall-validation.md
```

Numbering restarts within each independent lab category.

Technical reference documents use descriptive filenames without numerical prefixes unless an explicit sequence is required.

Troubleshooting case studies use numerical prefixes to maintain an organized incident history.

PowerShell script filenames should use descriptive verb-noun naming where practical.

Examples:

```text
Backup-HyperVVMs.ps1
Get-ServerHealth.ps1
```

The second example illustrates a naming convention and does not represent an existing script.

Repository-level files follow established conventions, including:

- README.md
- CONTRIBUTING.md
- .gitignore
- .gitattributes

## Markdown Documentation Standards

### Heading Hierarchy

Markdown documents use a consistent heading hierarchy.

| Markdown Syntax | Purpose |
| --- | --- |
| # | Document title |
| ## | Major section |
| ### | Subsection |
| #### | Additional subdivision when necessary |

Each document should contain one primary title.

Section headings should generally remain unnumbered.

Numbering should be reserved for procedural steps, ordered investigations, or other content where sequence is technically meaningful.

Bold text should not replace a structural heading when the content represents an independent subsection.

### Formatting Conventions

- Use fenced code blocks for commands, scripts, and terminal output.
- Specify the appropriate code block language when applicable.
- Use inline code formatting for commands, parameters, filenames, paths, Registry keys, and configuration identifiers.
- Use tables for structured configuration properties, comparisons, and validation results.
- Use bulleted lists for related items that do not require sequential execution.
- Use numbered lists for procedures where execution order matters.
- Use relative paths for links to repository documents and screenshots.
- Maintain consistent terminology throughout related documentation.
- Avoid unnecessary decorative formatting.

Formatting should improve technical readability rather than distract from the investigation.

### README Documentation Indexes

The root README serves as the primary project overview and navigation entry point.

Lab documentation indexes should use a consistent subsection heading and table structure.

Example:

```markdown
### Networking Lab Documentation

| Lab | Investigation |
| --- | --- |
| [Lab 01 — Network Infrastructure Baseline](docs/05-Networking/01-network-infrastructure-baseline.md) | Virtual networking, addressing, routing, and infrastructure inventory |
```

Documentation indexes should use the following conventions:

| Documentation Category | Heading Convention | Table Columns |
| --- | --- | --- |
| Lab Series | Subject Lab Documentation | Lab / Investigation |
| Troubleshooting | Troubleshooting Case Studies | Incident / Date / Status |
| Technical References | Technical References | Reference / Description |

Lab documentation links should include a concise description of the technical investigation.

The README should distinguish completed milestones from planned development.

New capabilities should not be described as implemented until the relevant configuration and validation have been completed.

## Lab Documentation Standards

### Recommended Document Structure

Technical lab documentation should generally include:

- Overview
- Objectives
- Lab Environment
- Technical Investigation
- Configuration and Command Interpretation
- Observed Results
- Security Considerations
- Diagnostic Methodology
- Validation Summary
- Scope and Limitations
- Conclusion

Individual sections may be adapted to the subject of the investigation.

Configuration changes should additionally include implementation, functional validation, and rollback information where applicable.

The document structure should support the technical investigation rather than impose unnecessary sections on simpler exercises.

### Environment Context

Lab documentation should identify the relevant environment and configuration.

Depending on the investigation, this may include:

- Host and virtual machine names.
- Operating system and application versions.
- Network addressing and virtual switch configuration.
- Active Directory domain and organizational unit information.
- Relevant user or administrative security context.
- Firewall profiles and policy stores.
- Storage configuration.
- Applicable prerequisites and system state.

Only information relevant to understanding or reproducing the investigation should be included.

Sensitive or unrelated infrastructure identifiers should be excluded or redacted.

## Diagnostic Methodology

### Question-Driven Troubleshooting

Technical investigations should begin with a clearly defined diagnostic question.

Commands should be selected according to the information required rather than executed indiscriminately.

Example:

**Diagnostic Question:** Which route will Windows select to communicate with the domain controller?

```powershell
Find-NetRoute -RemoteIPAddress 10.50.10.10
```

The resulting documentation should explain:

- Why the command was selected.
- Which properties are relevant.
- What the observed results establish.
- What the results do not establish.
- Which additional investigation may be required.

### Evidence-Based Investigation

Troubleshooting should follow a structured methodology:

1. Establish and reproduce the observed behavior.
2. Collect relevant configuration and diagnostic evidence.
3. Identify potential contributing factors.
4. Develop a testable hypothesis.
5. Select an appropriate validation method.
6. Perform a controlled test.
7. Evaluate the results.
8. Restore the intended configuration when required.
9. Document findings and remaining limitations.

Read-only diagnostic commands should be preferred during initial investigation.

Configuration changes should be introduced only when justified by the available evidence or the intended lab objective.

### OSI-Based Diagnostic Context

Networking investigations should identify the relevant OSI model context where useful.

| Layer | Diagnostic Context |
| --- | --- |
| Layer 1 — Physical | Physical connectivity and link status |
| Layer 2 — Data Link | Ethernet, MAC addresses, switching, and VLANs |
| Layer 3 — Network | IP addressing, routing, and ICMP |
| Layer 4 — Transport | TCP, UDP, ports, and connection establishment |
| Layers 5–7 | Session, presentation, and application behavior |

Real-world protocols and security mechanisms do not always map exclusively to a single OSI layer.

OSI classifications should therefore support diagnostic reasoning rather than imply rigid protocol boundaries.

For additional guidance, see the [Windows Network Diagnostics — Quick Reference](docs/Reference/network-diagnostics-reference-osi.md).

## PowerShell Standards

### Command Documentation

PowerShell commands should be documented with sufficient context to understand their purpose and execution requirements.

Where relevant, explain:

- Cmdlet purpose.
- Parameters and supplied arguments.
- Pipeline operations.
- Object properties and filtering.
- Required privileges.
- Execution environment.
- Expected and observed results.
- Potential configuration impact.

Commands should clearly distinguish execution on ARGUS from execution within a virtual machine.

Elevated execution requirements should be identified when applicable.

### Object-Based Administration

PowerShell investigations should emphasize object properties and structured data rather than relying exclusively on formatted terminal output.

Use appropriate cmdlets for the intended operation.

| Cmdlet | Purpose |
| --- | --- |
| Select-Object | Select or expand object properties |
| Where-Object | Filter objects according to specified conditions |
| Sort-Object | Organize objects according to property values |
| Format-Table | Present selected properties in tabular form |
| Format-List | Present properties in a vertical list |

Formatting cmdlets are intended for presentation and should generally appear at the end of a pipeline.

Formatted output should not be treated as a substitute for the original objects when additional processing is required.

### Automation Development

Administrative scripts should progressively incorporate:

- Descriptive variable and function names.
- Appropriate parameter validation.
- Separation of configuration from executable logic.
- Preflight checks before consequential operations.
- Structured error handling.
- Meaningful logging.
- Explicit success and failure conditions.
- Validation of resulting system state.
- Documentation of operational limitations.

Automation should be developed and tested incrementally.

Scripts that perform consequential operations should fail safely when required prerequisites are not satisfied.

Machine-specific configuration should remain separate from published configuration examples.

Credentials and secrets must not be embedded in scripts or committed to the repository.

## Screenshot and Visual Evidence Standards

### Screenshot Purpose

Screenshots provide supporting evidence of configuration, command execution, observed results, and functional validation.

Screenshots should supplement written documentation rather than replace technical explanations.

Relevant command output and configuration properties should also be summarized in text or tables when appropriate.

### Screenshot Organization

Screenshots should be stored within the relevant subject directory beneath `screenshots/`.

Examples:

```text
screenshots/security/
screenshots/networking/
screenshots/troubleshooting/
```

Screenshot filenames should use:

- A two-digit numerical prefix.
- Lowercase characters.
- Hyphen-separated descriptive terms.
- A consistent image extension, preferably PNG.

Examples:

```text
06-ipv4-neighbor-discovery.png
10-ad-dns-srv-record-discovery.png
16-icmpv4-firewall-exception-validation.png
```

Screenshot numbering should follow the established sequence within its directory.

Existing screenshots should not be renumbered unnecessarily.

### Figure Captions

Every embedded screenshot should include descriptive alternative text and a numbered figure caption.

Example:

```markdown
![Successful ICMPv4 connectivity following temporary firewall exception](../../screenshots/networking/16-icmpv4-firewall-exception-validation.png)

*Figure 2: Successful ICMPv4 connectivity following creation of the temporary firewall exception.*
```

Figure numbering follows the order of appearance within the individual document.

Figure numbering restarts at Figure 1 in each document.

The figure number does not need to match the numerical prefix of the screenshot filename.

Captions should describe the technical evidence presented by the image.

### Screenshot Quality

Published screenshots should:

- Clearly display relevant commands and output.
- Preserve sufficient context for interpretation.
- Use readable text and appropriate terminal dimensions.
- Avoid unnecessary desktop or application content.
- Preserve relevant property names and configuration values.
- Use consistent redaction practices.

Screenshots should not be altered in a manner that misrepresents the observed results.

Cropping and redaction are acceptable when they preserve the integrity of the relevant technical evidence.

## Security and Information Redaction

### Sensitive Information

The following information must not be committed to the repository:

- Passwords and authentication credentials.
- Private SSH keys.
- BitLocker recovery keys.
- Access tokens and API secrets.
- Sensitive authentication ticket material.
- Virtual machine disks and backup exports.
- Private machine-specific configuration files.
- Personal information unrelated to the lab.
- Other confidential or security-sensitive artifacts.

Additional infrastructure identifiers should be evaluated for publication according to their relevance and sensitivity.

### Screenshot Redaction

Solid, opaque red overlays are the established visual redaction convention for published screenshots.

Redactions should:

- Completely obscure the sensitive information.
- Clearly indicate that information has been intentionally removed.
- Preserve surrounding property names and relevant technical context.
- Be permanently incorporated into the published image.

Blur effects, translucent overlays, and removable annotation layers should not be relied upon for sensitive information removal.

Original screenshots containing unredacted information should remain outside the published repository.

Only sanitized image copies should be committed.

### Infrastructure Identifier Handling

Fictional lab identifiers and addressing may be retained when they are necessary to understand the documented investigation.

Examples include:

- ARGUS, DC01, and CLIENT01.
- corp.example.com.
- CORP.
- 10.50.10.0/24.
- Fictional employee accounts and departmental security groups.
- Standard service ports.

Host-specific identifiers, physical network details, hardware serial numbers, generated identifiers, and authentication artifacts should be evaluated individually.

The objective is to preserve technical usefulness without unnecessarily exposing sensitive environmental information.

### Repository Security Review

Before committing changes, review:

- Newly created files.
- Modified configuration files.
- Script contents.
- Screenshots and embedded images.
- Terminal output and diagnostic logs.
- Local configuration and generated artifacts.

The `.gitignore` file provides an additional safeguard but does not replace manual review.

Sensitive information that has already been committed may remain accessible through Git history even after removal from the current working tree.

Any accidental exposure should be assessed promptly, with affected credentials revoked or rotated where applicable.

## Controlled Configuration Changes

### Change Documentation

Configuration changes should identify:

- The reason for the change.
- The affected system or service.
- The relevant baseline configuration.
- The intended configuration.
- The expected result.
- Potential operational or security impact.
- The validation method.
- The rollback procedure, where applicable.

Changes should be limited to the scope necessary to achieve the intended objective.

### Functional Validation

Configuration state and functional behavior should be evaluated separately.

A successfully executed configuration command does not independently establish that the intended behavior has been achieved.

Validation should therefore include direct functional testing when practical.

Examples include:

| Configuration | Functional Validation |
| --- | --- |
| Workstation inactivity policy | Automatic workstation locking |
| Firewall exception | Successful communication using the permitted protocol |
| Process creation auditing | Generation of the expected security event |
| Backup export | VHDX validation and independent recovery testing |
| File permissions | Access testing using appropriate user security contexts |

Validation methods should reflect the actual operational objective.

### Rollback

Temporary diagnostic changes should be removed when the investigation is complete.

Rollback should be followed by functional revalidation where appropriate.

The documentation should distinguish between:

- Restoration of the tested behavior.
- Restoration of the relevant configuration.
- Comprehensive verification of the original system state.

A successful rollback test should not be described as complete configuration restoration unless the available evidence supports that conclusion.

## Technical Accuracy and Validation

### Evidence and Interpretation

Technical documentation should distinguish between:

| Evidence Category | Meaning |
| --- | --- |
| Observed Result | Information directly obtained during the investigation |
| Interpretation | Technical explanation supported by the observed evidence |
| Hypothesis | Potential explanation requiring additional validation |
| Expected Behavior | Anticipated result based on configuration or documented behavior |
| Limitation | Relevant condition not independently investigated or established |

Conclusions should remain proportional to the available evidence.

Avoid presenting assumptions, expected behavior, or hypothetical examples as verified results.

### Validation Results

Validation summaries should use clear and consistent result terminology.

| Result | Meaning |
| --- | --- |
| Pass | Defined validation criteria were satisfied |
| Fail | Defined validation criteria were not satisfied |
| Partial | Some validation criteria were satisfied |
| Not Tested | Validation was not performed |
| Not Applicable | Validation does not apply to the investigation |

A passing security validation may involve an intentionally unsuccessful operation, such as a denied connection or rejected access attempt.

The expected outcome should therefore be defined before interpreting the result.

### Scope and Limitations

Investigations should explicitly identify meaningful limitations.

Examples include:

- Protocol exchanges not independently captured.
- Untested communication paths.
- Configuration properties not examined.
- Recovery procedures not functionally validated.
- Unresolved diagnostic warnings.
- Hypotheses requiring additional investigation.

The lab is intended for education and practical infrastructure development.

Successful validation of individual controls does not establish comprehensive security, production readiness, or formal regulatory compliance.

## Troubleshooting Case Studies

Operational incidents should be documented separately from planned lab investigations when they provide reusable diagnostic value.

Troubleshooting case studies should generally include:

- Incident overview.
- Environment and security context.
- Observed symptoms.
- Diagnostic investigation.
- Identified cause or contributing factors.
- Remediation.
- Functional validation.
- Remaining limitations.
- Lessons learned.
- Incident status.

Root cause claims should be supported by the available evidence.

If the underlying cause remains unknown, the documentation should distinguish successful remediation from confirmed root cause identification.

Resolved incidents should be added to the troubleshooting index in the root README.

## Git and Version Control

### Change Review

Repository changes should be reviewed before staging and committing.

Useful Git commands include:

```powershell
git status
```

```powershell
git diff
```

```powershell
git diff --staged
```

Untracked files should be inspected separately because ordinary `git diff` does not display their contents.

Visual Studio Code Source Control may also be used to inspect individual changes.

The review should confirm that:

- Intended files are included.
- Unrelated changes are excluded.
- Sensitive information is not present.
- Documentation links resolve correctly.
- Screenshots render correctly.
- Markdown formatting remains consistent.
- Technical conclusions reflect the available evidence.

### Commit Messages

Commit messages should use concise, descriptive language that identifies the purpose of the change.

Use the imperative form where practical.

Examples:

```text
Document enterprise networking investigations
Add workstation security auditing validation
Update Hyper-V backup recovery procedures
Resolve WinGet source registration failure
Establish repository documentation standards
```

Commits should represent coherent units of work.

Avoid vague commit messages such as:

```text
Update files
Changes
Fix stuff
```

### Publication Validation

After pushing changes to GitHub, verify that:

- The intended commit is present.
- Updated documentation renders correctly.
- Relative links resolve.
- Embedded screenshots display correctly.
- Repository navigation remains consistent.
- No unintended or sensitive files were published.

Local validation and successful Git operations do not independently establish that the published repository renders as intended.

## Documentation Maintenance

Documentation should be updated when infrastructure configuration, administrative procedures, or validated findings change.

Historical investigations should preserve their original context.

Subsequent findings should be clearly identified rather than silently rewriting historical observations.

The root README should reflect the current environment, completed milestones, and planned development.

Existing documentation may be progressively updated to align with these standards.

Formatting improvements should preserve technical meaning and historical accuracy.

## Continuous Improvement

This repository represents an evolving enterprise infrastructure and cybersecurity learning environment.

Documentation and automation standards should be refined as new technologies, operational requirements, and administrative practices are introduced.

The objective is not documentation volume alone, but the development of a reliable technical knowledge base that demonstrates practical understanding, disciplined administration, and evidence-based problem solving.