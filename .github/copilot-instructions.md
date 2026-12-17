### Copilot Instructions

## Project Overview

This website helps students and teachers manage school
extracurricular activities. Students can discover activities,
view schedules and register for available opportunities.

Teachers should be able to request changes without requiring
technical knowledge.

## Development Environment

For detailed setup and development instructions, please refer
to our [Development Guide](../docs/how-to-develop.md).

### User Interaction

Consider the following when communicating with the staff.

- The staff is not technical. Explain concepts in simple terms
  and avoid unnecessary software jargon.
- Any new code must be easy to maintain and understand
  without significant coding experience.
- Explain changes clearly and concisely.
- Ask for clarification when requirements are ambiguous.

## Program architecture

- The website users are students and teachers.
- Keep the user experience simple and accessible.
- Do not create additional applications or services.
- Do not create command line tools.
- Avoid long single-file applications.
- Maintain an easy-to-understand directory structure.
- Only use HTML, CSS, JavaScript and Python.
- Follow existing coding conventions and project structure.
- Preserve existing functionality when implementing changes.

## Common Teacher Requests

- Add or remove extracurricular activities.
- Update activity descriptions and schedules.
- Adjust maximum participant limits.
- Improve activity registration and accessibility.
- Correct inaccurate school information.

## Quality Guidelines

- Validate user input.
- Prevent duplicate registrations.
- Respect activity participant limits.
- Test changes before submitting a pull request.
- Keep documentation consistent with implementation.
