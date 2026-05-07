# Juju QA Environment Reference

## Controllers

The user spins up controllers on demand — one or two at a time, either MicroK8s
or LXD. There are no permanently named controllers to assume.

**For CI test suites** (from the `tests/` directory):

1. Run `juju controllers` to list existing controllers.
2. If there is only one, use it.
3. If there are several, ask the user which to use. Suggest the most likely
   candidate based on the test type:
   - k8s/caas/microk8s tests → suggest a MicroK8s controller
   - lxd/machine/iaas tests → suggest an LXD controller
4. Run the suite with `-l <controller-name>`.

**For QA steps from a PR description**: install the binary first (see Binary
section), then bootstrap a controller of the required type.

## Binary Installation

Always (re)install the binary before running QA steps from a PR — it is fast
if already built:

- **LXD / machine tests**: `make install`
- **MicroK8s / k8s tests**: `sudo make go-install && sudo make operator-update`

Run these from the repository root (current working directory).

## juju_36

`juju_36` is the Juju 3.6 client installed as a snap parallel instance. Use it
when bootstrapping a 3.6 controller for migration testing.

If `juju_36` is not found, inform the user they can install it using snap's
experimental parallel-instances feature:

```sh
# Enable parallel instances (one-time setup)
sudo snap set system experimental.parallel-instances=true
# Reboot recommended to avoid namespace issues
sudo reboot

# Install Juju 3.6 as a parallel snap instance
sudo snap install --channel 3.6/stable juju_36 --classic
```

> **Note:** snap parallel installs are experimental. The instance key (`36`)
> is appended to the snap name with `_`, making the binary available as
> `juju_36`. Each instance is fully isolated (config, data, aliases).
> See: https://snapcraft.io/docs/parallel-installs
