
# Task 2: VPC Network and Subnet Plan

## 1. Usable addresses

A `/26` contains 64 total addresses. The provider keeps 5:

**64 − 5 = 59 usable addresses**

A `/22` contains 1,024 total addresses. The provider keeps 5:

**1,024 − 5 = 1,019 usable addresses**

## 2. Subnet sizes

| Tier | Hosts needed per zone | Calculation with 30% growth | Chosen block | Usable addresses |
|---|---:|---:|---:|---:|
| public | 40 | 40 × 1.3 = 52 | /26 | 59 |
| app | 410 | 410 × 1.3 = 533 | /22 | 1,019 |
| data | 18 | 18 × 1.3 = 23.4, rounded up to 24 | /27 | 27 |

## 3. Address plan

The proposed private network is `10.200.0.0/16`. It does not overlap any network listed in `existing-networks.csv`.

| Subnet | Zone | Tier | CIDR block |
|---|---|---|---|
| prod-public-a | a | public | `10.200.0.0/26` |
| prod-public-b | b | public | `10.200.0.64/26` |
| prod-public-c | c | public | `10.200.0.128/26` |
| prod-app-a | a | app | `10.200.16.0/22` |
| prod-app-b | b | app | `10.200.20.0/22` |
| prod-app-c | c | app | `10.200.24.0/22` |
| prod-data-a | a | data | `10.200.32.0/27` |
| prod-data-b | b | data | `10.200.32.32/27` |
| prod-data-c | c | data | `10.200.32.64/27` |

The nine subnet blocks are inside `10.200.0.0/16`. No two subnet blocks overlap.

## 4. Network drawing

```text
                              Internet
                                 |
                    Internet Gateway (IGW)
                                 |
       +-------------------------+-------------------------+
       |                         |                         |
     Zone a                    Zone b                    Zone c
+--------------+          +--------------+          +--------------+
| Public       |          | Public       |          | Public       |
|10.200.0.0/26 |          |10.200.0.64/26|          |10.200.0.128/26
+--------------+          +--------------+          +--------------+
       |                         |                         |
      NAT                       NAT                       NAT
       |                         |                         |
+--------------+          +--------------+          +--------------+
| App          |          | App          |          | App          |
|10.200.16.0/22|          |10.200.20.0/22|          |10.200.24.0/22|
+--------------+          +--------------+          +--------------+

+--------------+          +--------------+          +--------------+
| Data         |          | Data         |          | Data         |
|10.200.32.0/27|          |10.200.32.32/27          |10.200.32.64/27|
| No internet  |          | No internet  |          | No internet  |
+--------------+          +--------------+          +--------------+

import ipaddress

blocks = [
    "10.200.0.0/26", "10.200.0.64/26", "10.200.0.128/26",
    "10.200.16.0/22", "10.200.20.0/22", "10.200.24.0/22",
    "10.200.32.0/27", "10.200.32.32/27", "10.200.32.64/27",
]

networks = [ipaddress.ip_network(block) for block in blocks]

for i, first in enumerate(networks):
    for second in networks[i + 1:]:
        assert not first.overlaps(second), f"Overlap: {first} and {second}"

print("No subnet overlaps.")
