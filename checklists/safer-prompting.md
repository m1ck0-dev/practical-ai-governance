# Safer Prompting & System Design Checklist

A practical checklist for independent creators and small teams working with language models and AI tools.

## 1. System Prompt / Instructions
- [ ] Does the system prompt clearly define the AI’s role and boundaries?
- [ ] Are important limitations and refusal rules stated explicitly?
- [ ] Is the AI instructed to admit uncertainty when appropriate?
- [ ] Does it avoid encouraging overconfident or absolute statements?

## 2. Handling Sensitive or High-Risk Topics
- [ ] Are there clear instructions for how the AI should respond to harmful, illegal, or dangerous requests?
- [ ] Is the AI told to avoid giving advice in high-stakes domains (medical, legal, financial) without strong disclaimers?
- [ ] Are self-harm, violence, and exploitation topics handled carefully?

## 3. Reducing Hallucinations & Errors
- [ ] Is the AI encouraged to say “I don’t know” or “I’m not sure” when information is missing?
- [ ] Are users reminded to verify important facts?
- [ ] For tasks requiring accuracy, is grounding in provided sources or tools encouraged?

## 4. User Interaction Design
- [ ] Are users clearly informed when they are interacting with AI?
- [ ] Is there guidance on how users should interpret or verify outputs?
- [ ] Are there simple ways for users to correct or challenge the AI?

## 5. Testing & Red-Teaming
- [ ] Have you tested the system with tricky, ambiguous, or adversarial prompts?
- [ ] Have you checked how it responds to attempts to bypass rules?
- [ ] Have edge cases and failure modes been reviewed?

## 6. Iteration
- [ ] Is there a process for updating the system prompt based on real usage and failures?
- [ ] Are changes to prompts documented?

---

**Notes / Specific Prompt Rules**  
(Write any important custom instructions or patterns used in this project)

**Date reviewed:**  
**Reviewed by:**
