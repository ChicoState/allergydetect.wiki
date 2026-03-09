# Phase I: Analyzing Users, Competitors, and Initial Designs

## Introduction

AllergyDetect addresses a common and risky shopping problem: people with food allergies or on diets must make fast decisions in the store, but ingredient labels and “may contain” warnings are inconsistent, confusing, and easy to misread under time pressure. Phase I focused on understanding users’ goals and pain points, examining existing competitor solutions, and translating those insights into early design recommendations for our initial MVP.

## Methods

When researching AllergyDetect, our team used multiple methods to better understand user needs and identify what existing software does well and where they fall short. The first method we used was brainstorming personas and scenarios, where we wrote realistic situations to show the challenges for people with allergies/diets when shopping. We focused on time pressure, shopping between classes or work, stress from unclear labeling, and general reassurance. Each scenario was written to capture the user’s goal, context, constraints, and what a successful use of the product looks like.

Next, we performed a competitive analysis by reviewing allergy and other food scanning apps that users might already know or use. We compared how these tools handle setup, scanning and search flows, and how they show results specifically when information is uncertain or includes may contain warnings. We noted patterns in what competitors main purpose is, where problems with users might occur, and which features seem most important to include in our project. 

After competitive analysis, we conducted a heuristic evaluation using Nielsen’s usability heuristics on the competitor that was most similar to our intended project. Each team member examined common tasks such as setting up allergies, scanning or searching for a product, interpreting the results, and recovering from mistakes. We recorded scores and notes for each heuristic to identify the strengths and weaknesses.

Finally, we created personas and scenarios to represent different user types and contexts, such as users with severe allergies, users under time pressure, and users confused by cross contamination warnings. These personas helped us turn findings from the earlier methods into user centered goals. Based on our findings, we produced very early design sketches that shows the work flow; home page, results page, scanning process, and profile page.

## Findings

From our brainstorming of personas and scenarios, we found that users with allergies often shop under time pressure and cannot spend long reading ingredient labels. Many of our personas would need to make decisions quickly while moving through the store, such as between classes or after work. So inconsistent labels and “may contain” simply wouldn’t cut it. The scenarios showed users that want a very fast and clear answer about whether a product is safe.

From the competitive analysis of existing food scanning and allergy apps, we found that many competitors focus on nutrition tracking or dieting instead of allergens. Some apps allow barcode scanning, but most of the time they just present a long list of nutrition info rather than a safe or not safe text. Additionally, competitor apps sometimes present uncertain warnings like “may contain traces” without clearly communicating the level of risk. With this in mind we can see that clarity and speed are very important improvements.

The heuristic evaluation revealed lots of issues in competitor applications. Some apps don’t let you see the system status, because users are not shown whether the app is currently scanning, searching, or loading product information. We also noticed issues with matching between the system and the real world, ingredients were overly technical and difficult for non-expert users to understand. Error prevention was also weak in some apps if a product was not found in the database there wouldn’t be any text displayed; no help for the users was provided on what to do next.

Finally, our personas and scenarios let us deduce that different users may interact with the system in different ways. For example, users with severe allergies prioritize safety warnings and reliability above all else. On the other side, users with dietary restrictions may focus more on ingredient filtering even though that is not the primary focus of our app. Some users might also prefer manual product lookup when scanning fails. With all this in mind we identified lots of key features for our design, like simple profile setups, quick large scan and scan again button, and a results page with SAFE or NOT SAFE as the main emphasis.


## Conclusions

Across our personas and scenarios, competitive analysis, and heuristic evaluation, we discovered that AllergyDetect should be designed around fast decisions. Users that often shop with limited time and are anxious about their allergies. The MVP should perform a simple workflow: scan -> verdict -> and explanation if they want it. Instead of displaying too much information as many competitors do, AllergyDetect should give a surface level answer like SAFE, NOT SAFE, or WARNING. The option for an explanation showing what triggered the decision is a great addition as well.

Our findings also showed that uncertainty is where users struggle the most, like when there's a cross contamination or may contain warning. When information is incomplete or may contain warnings appear, the app should explain why the result is uncertain and offer a next step, such as "treat as unsafe", or "view flagged warning text". This will reduce stress and help users make choices instead of giving up their purchase.

Lastly, competitor weaknesses suggest that AllergyDetect should improve system feedback. The scan flow must clearly show system status; scanning, loading, found, not found. Users should always have recovery options too: an obvious scan again button, manual search if scanning fails, and quick access to edit allergies if results don’t match their profile.

## Caveats

A major limitation of this phase is that we do not have any user testing data yet. Many of our early conclusions are based on the personas and scenarios we brainstormed and on evaluating competitor apps, which means some assumptions may not show the real user behavior. In addition, our competitor testing was limited to a small set of apps and a limited number of scanned products, so database coverage and accuracy may be different depending on region, brands, or how available the product is.

Heuristic evaluation identifies the usability problems but does not measure actual success rates with real users. Finally, allergy decision making is very personal. Some Users could interpret a warning sign differently. Because of these caveats, future phases should include user feedback from our group mates and testing.