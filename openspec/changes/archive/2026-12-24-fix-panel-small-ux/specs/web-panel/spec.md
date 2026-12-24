# Delta: web-panel (fix-panel-small-ux)

## ADDED Requirements

### Requirement: A verify link that names no tracked file is explained

The verify page SHALL show a short notice, above its normal content, when it is opened with a
numeric file id that names no file the user tracks. The notice SHALL be the same whether the id is
unknown or belongs to another user's file, so that it reveals nothing about other users' files. A
file value that is not a number SHALL be ignored and the normal page rendered, never a raw error.

#### Scenario: A stale link

- **WHEN** the operator opens the verify page with an id that names no file
- **THEN** the page SHALL say the link matches no file they track, above the normal search

#### Scenario: Another user's file

- **WHEN** the id belongs to another user's file
- **THEN** the page's content SHALL be identical to that for an unknown id

#### Scenario: A value that is not a number

- **WHEN** the file value is not a number
- **THEN** the normal verify page SHALL render without a notice

### Requirement: A running verification is visible on the row that started it

A verify result row SHALL show that its check is running from the click until the answer arrives, and
SHALL NOT start a second check meanwhile. The check asks an external service and can take seconds; a
row that doesn't react invites another click.

#### Scenario: A row is clicked

- **WHEN** the operator selects a file in the verify page's list and the check is still running
- **THEN** that row SHALL show a progress state in words and SHALL ignore further clicks

### Requirement: Guidance and counts link to what they name

A collection card's count of new files SHALL open that collection's file browser filtered to its new
files. This is a way to see them, not a task: the count SHALL stay worded as information. A
never-stamped file's verify card SHALL link the collection it names, which is where the control that
stamps it lives.

#### Scenario: Opening the new files

- **WHEN** the operator follows the new-files count on a collection card
- **THEN** the collection's file browser SHALL list exactly the files whose status is new

#### Scenario: The never-stamped card

- **WHEN** the verify card says that a file has no proof yet
- **THEN** the collection it names SHALL be a link to that collection's view

## MODIFIED Requirements

### Requirement: The health pill names what is degraded and links to it

The panel's health indicator SHALL be an interactive link to the collections list, carrying a
**visible** label that states how many collections are degraded — not a tooltip, because a tooltip is
never shown on a touch device, which leaves a single word with no way to learn more. The pill SHALL
NOT show an endpoint path such as `/healthz`: it opens the collections list, and a visible path reads
as the address the link leads to.

Every health figure the **panel** renders — the indicator's verdict, its count, and the per-card
stale markers — SHALL be computed over the **current user's own collections** only. The indicator
names a number and then sends the operator to a list where the collections behind that number are
supposed to be identified; a fleet-global count rendered above an owner-scoped list is a number with
no referent on the page it links to, which is the same "computes one thing, shows another" defect
this indicator is being fixed for. The machine-facing `GET /healthz` endpoint SHALL remain
fleet-global (see the app-runtime capability): it monitors the installation, and the two surfaces
answer different questions.

The indicator SHALL NOT assert a health verdict it has not computed. Before the first health poll of
a page has answered, it SHALL render a neutral "checking" state; it SHALL NOT render a healthy state
as a placeholder.

The indicator SHALL also fail **closed**: a health poll that does not produce a verdict SHALL NOT
leave the previous verdict displayed. Where the failure is reachable by the server (the health
computation itself raising), the poll SHALL answer with a rendered non-healthy "health check failed"
state rather than an error status, since an error status is not swapped into the page. Where it is
not (a failing request dependency, a transport error, a timeout), the rendered indicator SHALL carry
a client-side error hook that replaces the standing verdict with the same failed state. A previously
healthy indicator surviving a datastore or transport outage is the same fabricated assurance as a
placeholder verdict, and a more durable one, because every subsequent poll fails the same way. There SHALL be exactly one health indicator implementation in the panel: no page
SHALL hand-render a duplicate of it, and no page SHALL show a static health status that is computed
from nothing.

Each collection whose scan freshness is stale SHALL be marked as such on its own collection card, in
words rather than by colour alone, so that following the pill's link identifies the collection the
pill was talking about. The per-collection freshness records the panel reads SHALL carry the
collection's identifier, so a card can be matched to its freshness without matching on a name.

#### Scenario: A degraded pill names the number and links to the list

- **WHEN** one collection's scan freshness is stale
- **THEN** the health indicator SHALL render as a link to the collections list with a visible label
  naming that one collection is degraded

#### Scenario: The pill claims nothing before it has been computed

- **WHEN** a panel page is rendered before its health poll has answered
- **THEN** the health indicator SHALL render a neutral checking state and SHALL NOT render a healthy
  verdict

#### Scenario: A failed health poll does not leave a health claim standing

- **WHEN** the indicator has rendered a healthy verdict and a subsequent poll fails, whether because
  the health computation raises or because the request never reaches the handler
- **THEN** the indicator SHALL stop claiming health and SHALL show a non-healthy "health check
  failed" state until a poll produces a verdict again

#### Scenario: The stale collection is identified where the link lands

- **WHEN** the operator follows the degraded health indicator to the collections list
- **THEN** the stale collection's card SHALL carry a marker naming its scan as overdue

#### Scenario: The panel's health is scoped to the viewer

- **WHEN** another user's collection is stale in multi-user mode while every collection the viewer
  owns is fresh
- **THEN** the viewer's health indicator SHALL report healthy and none of the viewer's collection
  cards SHALL carry a stale marker, while `/healthz` SHALL still report the installation degraded

#### Scenario: A card is matched to its freshness by identity, not by name

- **WHEN** two collections owned by different users share the same name and one of them is stale
- **THEN** the stale marker SHALL appear only on the card of the collection whose identifier the
  freshness record carries

#### Scenario: No page shows a fabricated health status

- **WHEN** the settings page's health-endpoint documentation is rendered
- **THEN** it SHALL NOT display a health status pill that is not derived from a health computation

### Requirement: The global search control performs a search

The top-bar search control SHALL submit its query and land the operator on the verify page with
that query applied to the tracked-file search, rendering the same bounded, owner-scoped results
the verify page's own search produces — including its empty state for a query with no matches. A
control rendered in the page chrome SHALL NOT be inert: a search box that accepts typing and does
nothing on submit is a silent failure of the most prominent control on the page, and either works
or is not rendered. The control SHALL be visible and usable at phone widths too.

The navigation SHALL preserve the query so the verify page's search input arrives pre-filled with
it, and refining the search from there SHALL behave exactly as searching on the verify page
directly.

The control's placeholder and accessible name SHALL advertise only the search the backend
performs (file names and paths). Advertising a hash search that the backend does not perform is
the same silent failure in a different place: the operator pastes a digest and reads "no
matches" as "this digest is not tracked".

#### Scenario: The placeholder does not promise an unsupported search

- **WHEN** the top-bar search control renders
- **THEN** its placeholder and accessible name SHALL describe a file-name/path search and SHALL
  NOT advertise hash search unless a digest lookup is actually implemented

#### Scenario: Submitting a query from the top bar

- **WHEN** the operator types a query into the top-bar search box on any page and submits
- **THEN** the panel SHALL navigate to the verify page with the query applied, showing the
  tracked-file search results for that query with the query visible in the search input

#### Scenario: A query with no matches

- **WHEN** the submitted query matches no tracked file the operator owns
- **THEN** the verify page SHALL render its existing no-matches empty state, not a blank region
  and not another user's files

#### Scenario: An empty submission

- **WHEN** the operator submits the top-bar search with an empty query
- **THEN** the panel SHALL land on the verify page in its default state and SHALL NOT render an
  error

#### Scenario: The search is reachable on a phone

- **WHEN** any panel page is shown at a phone width (390 px)
- **THEN** the top-bar search SHALL be visible without opening a menu

### Requirement: The status bar and the coverage ratio each name what they measure

The collection card's file-status bar SHALL carry an accessible label naming it as a breakdown of
file statuses and stating the counts it renders, and the notarization coverage line SHALL name
the population its denominator counts (the collection's present files). The two figures sit
adjacent and measure different things; unlabelled, a fully-green status bar over a low anchored
ratio reads as a contradiction on the product's headline claim. The labels SHALL derive from the
same counts the visuals render from, so the label and the picture cannot drift apart.

The collection view and the dashboard's fleet-wide proofs tile SHALL name the same population in the
same words as the card, for the ratio and for the completeness claim alike.

#### Scenario: The segbar is labelled

- **WHEN** a collection card renders its file-status bar
- **THEN** the bar SHALL expose a label (accessible name and hover text) identifying it as file
  status and stating the ok/new/modified/missing counts it depicts

#### Scenario: The anchored ratio names its denominator

- **WHEN** a collection card renders a notarization coverage ratio
- **THEN** the wording SHALL state that the denominator counts the collection's present files, so
  the deliberate exclusion of missing files from the denominator is stated rather than implied

#### Scenario: The completeness claim also names its population

- **WHEN** a collection's stampable files are all confirmed while the collection also has
  missing files (so the confirmed count is below the total file count)
- **THEN** the completeness wording SHALL name the population it covers ("all N present files
  anchored" rather than a bare "all confirmed"), so a count that visibly disagrees with the
  card's total is explained on the card itself

#### Scenario: Labels agree with the visual

- **WHEN** the file-status bar renders segments for a collection's counts
- **THEN** the label's counts SHALL be the same values the segments are sized from

#### Scenario: A nonzero status is never rendered invisible

- **WHEN** a nonzero status count's proportional segment width would round to zero (one modified
  file in a two-hundred-thousand-file collection)
- **THEN** the bar SHALL still render a visible marker for that status (a minimum segment
  width), so the visual can never contradict its own label by showing a fully-green bar over a
  stated issue

#### Scenario: The collection view and the fleet tile use the card's wording

- **WHEN** every present file of the notarized collections has a confirmed proof while another file
  is missing
- **THEN** the collection view and the dashboard's proofs tile SHALL say "all N present files
  anchored", with N excluding the missing file, and SHALL NOT say a bare "all confirmed"
