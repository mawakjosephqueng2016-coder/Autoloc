# Fetch and cascade strategy — AutoLoc

All associations use `FetchType.LAZY`, so related data is loaded only when it is accessed.
Cascade is used only where the child has no independent lifecycle.

| Association | Owning side (FK) | Fetch | Cascade | Justification |
|---|---|---|---|---|
| Contrat → Paiement (1-N) | Paiement (`contrat_id_contrat`) | LAZY | ALL + orphanRemoval | A payment depends on its contract: it is saved with it and removed with it. |
| Agence → Vehicule (1-N) | Vehicule (`agence_id`) | LAZY | None | A vehicle survives the deletion of an agency (it can be moved to another one). |
| Agence → Employe (1-N) | Employe (`agence_id`) | LAZY | None | An employee has an independent lifecycle; deleting an agency must not delete people. |
| Vehicule ↔ Equipement (N-N) | Vehicule (join table `vehicule_equipement`) | LAZY | None | Equipment is shared between vehicles, so deleting a vehicle must not delete it. A `Set` avoids duplicates and bag-fetch problems. |
| Client → Reservation (1-N) | Reservation (`client_id`) | LAZY | PERSIST | New reservations added to a client are saved with it, but deleting a client must not silently delete reservations. |
| Reservation → Vehicule (N-1) | Reservation (`vehicule_id`) | LAZY | None | The vehicle exists independently of its reservations. |
| Reservation ↔ Contrat (1-0..1) | Contrat (`reservation_id`, unique) | LAZY | ALL (on Reservation) | A contract only exists for a reservation, so it follows the reservation's lifecycle. |
| Vehicule → Maintenance (1-N) | Maintenance (`vehicule_id`) | LAZY | PERSIST | Maintenance records are created through the vehicle, but are not deleted automatically with it. |

## Notes

- `@ManyToOne` and `@OneToOne` default to EAGER in JPA; they are set to LAZY explicitly to avoid loading chains of related objects.
- Collections (`@OneToMany`, `@ManyToMany`) are LAZY by default and kept LAZY. Reading them outside a transaction can raise `LazyInitializationException`; when the data is needed there, use an explicit fetch query or a DTO projection.
- On the inverse side of a `@OneToOne` (`Reservation.contrat`), Hibernate cannot always apply LAZY without bytecode enhancement, so this side may still be loaded eagerly.
- All bidirectional associations use `mappedBy` on the inverse side, so no extra foreign key or join table is created (the only join table is `vehicule_equipement`).
- Lombok `@Data` is avoided on entities; targeted `@Getter`/`@Setter` prevent infinite loops in `toString`/`equals`/`hashCode`.
