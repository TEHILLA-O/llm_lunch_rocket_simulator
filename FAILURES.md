# Failure modes, fixes, and results

Honest engineering notes for this project. Nothing here is invented for polish.

## What can go wrong

- **A reward the agent can game.** The dense reward lets a policy hover near the pad until the episode is cut off and still score well without risking the crash penalty. Impact: training curves that look like progress without any landings. Mitigation: the incentive is documented in `docs/research/protocol.md` and landings are counted separately.
- **Expecting real flight physics.** It is a 2D rigid body with no atmosphere, no drag and no landing gear suspension, and touchdown is decided on the first contact step. Impact: behaviour that would not carry over to a real lander.
- **Assuming a trained lander exists.** No policy that lands reliably is included or claimed.
- **The optional language model controller.** Impact: slow or inconsistent actions compared with the PPO agent. Mitigation: it is optional and the simulator runs without it.

## What went wrong

1. **A short training run landed zero times.** On 1 November 2026 an 8,192 step run finished with 0 landings. It was a pipeline check, not a training result, and whether PPO can learn to land under this reward has not been measured yet.

## Results

- 1 November 2026: 45 pytest passed, the frontend built, and the API create, start, checkpoints and analytics endpoints worked.
- There is no CI workflow yet.
