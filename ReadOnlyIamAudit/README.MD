This policy allows read-only access. Actions include:
1. `iam:GetUser`
2. `iam:ListUsers`
3. `iam:ListMFADevices`
4. `iam:GetAccountSummary`

The second statement explicitly denies `iam:GetAccountSummary`, even though it appears
in the first statement. This tests that an explicit Deny overrides an Allow.

# Results
Attached this policy to a role that required MFA.

- What was blocked:
Creating users, opening S3 and other actions not in the policy were denied, because nothing allowed them. `iam:GetAccountSummary` was denied even though the policy allowed it, because the explicit Deny wins.

What was learned:
- Implicit deny: if nothing allows the action, it's blocked, but another policy can override it by allowing the action.

- Explicit Deny: Always wins regardless of how the other policy is structured.

- iam:* is not good practice as it allows too much permissions like allowing someone to attach admin permissions to themselves.