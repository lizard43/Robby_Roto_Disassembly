# DNA Design Reference — Robby Roto

Reusable design techniques recovered from the original implementation. Original locations identify the mechanism; reuse notes describe applications for new development. Detailed implementation remains in the linked reference.

| ID | Pattern | Original implementation | Reuse | Reference |
| --- | --- | --- | --- | --- |
| RR-D01 | Actor-specific tasks | TERSE blocks 44–53, 127–129, 205, 258 | Separate actor vocabulary and task responsibilities from interrupt-level input monitoring. | [Source / reference](../docs/Robby_Roto_TERSE_source_index.md) |
| RR-D02 | Graph routing and path state | TERSE blocks 73–74, 138–142, 204 | Factor pathfinding into queue/tree exploration and target-directed path selection. | [Source / reference](../docs/Robby_Roto_TERSE_source_index.md) |
| RR-D03 | Vector mathematics | TERSE blocks 160–164, 183, 190–192 | Reusable distance, delta, division and bearing vocabulary for actor movement. | [Source / reference](../docs/Robby_Roto_TERSE_source_index.md) |

See the [DNA Design Reference index](https://github.com/astrocadester/astrocadester/blob/main/dna-design-reference.md) for related implementations. Add established discoveries here with stable IDs, source locations, reusable applications and hardware or runtime preconditions.
