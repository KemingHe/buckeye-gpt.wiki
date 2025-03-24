# Project State Report

Last updated on March 24th 2025

## Technical Architecture

- **Frontend**: DaisyUI/Tailwind CSS
- **Backend**: LangChain wrapper around OpenAI's gpt-4o API
- **Framework**: Single NextJS application
- **Deployment**: Vercel
- **Authentication**: Passwordless email-based authentication

## Existing Features & User Stories

1. **Basic Chat Interface**

   - Users can access the site at https://buckeye.chat
   - ChatGPT/GitHub Copilot-like interface
   - Text input with submit functionality
   - Basic LLM response display (mini model for unauthenticated users)

2. **Authentication Flow**

   - Login/signup button accessible from main interface
   - Passwordless signin using OSU email
   - Email verification process
   - Authenticated users get access to enhanced model (gpt-4o)

3. **Session Management**

   - Sign out button for authenticated users
   - Confirmation page for sign out action
   - Redirect to chat page with downgraded model access after sign out

## Missing Features (Compared to CFP Vision)

- No intelligent agent networks
- No web browsing capabilities
- No self-hosting options yet
- Limited accessibility features
- No LangGraph implementation

## Planned Migration

### Immediate Focus

- Complete frontend migration from DaisyUI/Tailwind to Mantine
- Implement vanilla CSS modules per component
- Establish Storybook for component development and testing

### Migration Benefits

- Improved accessibility through Mantine's built-in ARIA support
- Reduced technical debt (avoiding Tailwind v4 breaking changes)
- More feature-rich UI components
- Better component isolation and testing
- Simplified state management for accessibility

### Migration Constraints

- Must maintain all existing functionality
- Ensure smooth user experience during transition
- Preserve authentication flows

## Strategic Goals

To reaching proposed state envisioned in JSConf NA 2025 CFP

### Technical Aspirations

- Full TypeScript implementation
- LangChain/LangGraph integration
- Agent networks comparable to commercial services
- Self-hosting capabilities
- Cost-optimized AI capabilities

### Value Propositions

1. **Democratized AI Access**

   - Free alternative to paid services
   - University student focus

2. **Accessibility Excellence**

   - WCAG compliance
   - Screen reader optimization
   - Inclusive design principles

3. **Privacy Preservation**

   - Self-hosting options
   - Data sovereignty

4. **Educational Platform**

   - Free access for university students
   - Comprehensive documentation for contributors

5. **Engineering Quality**

   - Professional-grade documentation
   - Test automation
   - CI/CD pipelines
   - Changelog automation
