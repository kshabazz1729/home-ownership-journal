<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Digital Home Ownership Preparation Journal: Agent Edition</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@100..900&display=swap" rel="stylesheet">
    <style>
        body { font-family: 'Inter', sans-serif; background-color: #f8fafc; }
        .journal-container { max-width: 900px; }
        .accordion-header { cursor: pointer; transition: background-color 0.2s; }
        /* Increased max-height to accommodate more detailed content */
        .accordion-content { max-height: 0; overflow: hidden; transition: max-height 0.6s ease-in-out, padding 0.6s; }
        .accordion-content.open { max-height: 2000px; padding-top: 1.5rem; padding-bottom: 1.5rem; }
    </style>
</head>
<body class="p-4 sm:p-8">

    <div class="journal-container mx-auto">
        <header class="text-center mb-10 p-6 bg-white shadow-xl rounded-2xl border-t-4 border-blue-600">
            <h1 class="text-4xl font-extrabold text-blue-800">The 10-Phase Buyer Blueprint: Getting the Best Deal</h1>
            <p class="mt-2 text-xl text-gray-600">Your expert-guided journal focused on financial strategy, maximum resources, and negotiation leverage.</p>
        </header>

        <main class="space-y-4">

            <!-- Helper function for Accordion Toggle -->
            <script>
                const toggleAccordion = (element) => {
                    const content = element.nextElementSibling;
                    const icon = element.querySelector('svg');
                    const isOpen = content.classList.contains('open');

                    // Close all other accordions
                    document.querySelectorAll('.accordion-content').forEach(c => {
                        if (c !== content) {
                            c.classList.remove('open');
                            c.previousElementSibling.querySelector('svg').classList.remove('rotate-180');
                        }
                    });

                    // Toggle the current one
                    if (isOpen) {
                        content.classList.remove('open');
                        icon.classList.remove('rotate-180');
                    } else {
                        content.classList.add('open');
                        icon.classList.add('rotate-180');
                    }
                };
            </script>
            
            <!-- Phase 1: Financial Foundation & Job Stability -->
            <section class="bg-white rounded-xl shadow-lg border border-blue-100">
                <div class="accordion-header p-6 flex justify-between items-center bg-blue-50 hover:bg-blue-100 rounded-t-xl" onclick="toggleAccordion(this)">
                    <h2 class="text-xl font-semibold text-blue-700">Phase 1: Financial Readiness & Job Tracker</h2>
                    <svg class="w-6 h-6 text-blue-500 transform transition-transform duration-300" fill="none" stroke="currentColor" viewBox="0 0 24 24" xmlns="http://www.w3.org/2000/svg"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 9l-7 7-7-7"></path></svg>
                </div>
                <div class="accordion-content px-6 transition-all duration-600 ease-in-out">
                    <div class="space-y-6">
                        <h3 class="text-lg font-bold text-gray-800 border-b pb-1">Credit & DTI Optimization</h3>
                        <div class="grid sm:grid-cols-2 gap-4">
                            <label class="block">
                                <span class="text-sm font-medium text-gray-600">Target Credit Score (740+ for best rates)</span>
                                <input type="number" placeholder="Current Score" class="mt-1 block w-full rounded-md border-gray-300 shadow-sm p-2 bg-gray-50">
                            </label>
                            <label class="block">
                                <span class="text-sm font-medium text-gray-600">Monthly Debt-to-Income (DTI) %</span>
                                <input type="text" placeholder="Target 36% or less" class="mt-1 block w-full rounded-md border-gray-300 shadow-sm p-2 bg-gray-50">
                            </label>
                        </div>
                        
                        <h3 class="text-lg font-bold text-gray-800 border-b pb-1">Employment History (Job Tracker)</h3>
                        <textarea placeholder="List all employers for the last 2 years (required for lending)..." class="w-full p-2 border rounded-md text-sm bg-gray-50"></textarea>
                    </div>
                </div>
            </section>

            <!-- Phase 2: Savings Plan & Fund Protection -->
            <section class="bg-white rounded-xl shadow-lg border border-blue-100">
                <div class="accordion-header p-6 flex justify-between items-center bg-blue-50 hover:bg-blue-100" onclick="toggleAccordion(this)">
                    <h2 class="text-xl font-semibold text-blue-700">Phase 2: Aggressive Savings Plan & Cash Flow</h2>
                    <svg class="w-6 h-6 text-blue-500 transform transition-transform duration-300" fill="none" stroke="currentColor" viewBox="0 0 24 24" xmlns="http://www.w3.org/2000/svg"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 9l-7 7-7-7"></path></svg>
                </div>
                <div class="accordion-content px-6 transition-all duration-600 ease-in-out">
                    <div class="space-y-6">
                        <h3 class="text-lg font-bold text-gray-800 border-b pb-1">The Savings Plan</h3>
                        <div class="grid sm:grid-cols-3 gap-4">
                            <label class="block">
                                <span class="text-sm font-medium text-gray-600">Down Payment Goal</span>
                                <input type="number" placeholder="$XX,XXX" class="mt-1 block w-full rounded-md border-gray-300 shadow-sm p-2 bg-gray-50">
                            </label>
                            <label class="block">
                                <span class="text-sm font-medium text-gray-600">Closing Costs Fund (3-5%)</span>
                                <input type="number" placeholder="$X,XXX" class="mt-1 block w-full rounded-md border-gray-300 shadow-sm p-2 bg-gray-50">
                            </label>
                            <label class="block">
                                <span class="text-sm font-medium text-gray-600">Post-Close Emergency Fund (6 Months PITI)</span>
                                <input type="number" placeholder="$X,XXX" class="mt-1 block w-full rounded-md border-gray-300 shadow-sm p-2 bg-gray-50">
                            </label>
                        </div>
                        <p class="text-sm text-red-600 font-medium">Agent Tip: Do NOT make any large deposits or transfers (gifts, large bonuses) without alerting your lender first. This is crucial for underwriting!</p>
                    </div>
                </div>
            </section>

            <!-- Phase 3: Resource Hunt: Grants & Rebates -->
            <section class="bg-white rounded-xl shadow-lg border border-blue-100">
                <div class="accordion-header p-6 flex justify-between items-center bg-blue-50 hover:bg-blue-100" onclick="toggleAccordion(this)">
                    <h2 class="text-xl font-semibold text-blue-700">Phase 3: The Resource Hunt: Grants, Rebates, & Assistance</h2>
                    <svg class="w-6 h-6 text-blue-500 transform transition-transform duration-300" fill="none" stroke="currentColor" viewBox="0 0 24 24" xmlns="http://www.w3.org/2000/svg"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 9l-7 7-7-7"></path></svg>
                </div>
                <div class="accordion-content px-6 transition-all duration-600 ease-in-out">
                    <div class="space-y-6">
                        <h3 class="text-lg font-bold text-gray-800 border-b pb-1">Down Payment Assistance (DPA) Programs</h3>
                        <ul class="list-none space-y-2 text-gray-700">
                            <li class="flex items-center"><input type="checkbox" class="mr-2 rounded text-blue-600"><span class="font-medium">State/Local DPA Check (e.g., city housing authority bonds)</span></li>
                            <li class="flex items-center"><input type="checkbox" class="mr-2 rounded text-blue-600"><span class="font-medium">FHA/VA/USDA Eligibility (Government-backed loans)</span></li>
                        </ul>
                        <h3 class="text-lg font-bold text-gray-800 border-b pb-1">Realtor/Lender Rebates</h3>
                        <p class="text-sm text-gray-500">Discuss potential commission rebates or lender credits with your team to help cover closing costs.</p>
                        <label class="block">
                            <span class="text-sm font-medium text-gray-600">Estimated Total Resources Secured (Grants + Rebates)</span>
                            <input type="number" placeholder="$0" class="mt-1 block w-full rounded-md border-gray-300 shadow-sm p-2 bg-gray-50">
                        </label>
                    </div>
                </div>
            </section>

            <!-- Phase 4: Lender & Pre-Approval Strategy -->
            <section class="bg-white rounded-xl shadow-lg border border-blue-100">
                <div class="accordion-header p-6 flex justify-between items-center bg-blue-50 hover:bg-blue-100" onclick="toggleAccordion(this)">
                    <h2 class="text-xl font-semibold text-blue-700">Phase 4: The Strategic Pre-Approval & Rate Lock</h2>
                    <svg class="w-6 h-6 text-blue-500 transform transition-transform duration-300" fill="none" stroke="currentColor" viewBox="0 0 24 24" xmlns="http://www.w3.org/2000/svg"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 9l-7 7-7-7"></path></svg>
                </div>
                <div class="accordion-content px-6 transition-all duration-600 ease-in-out">
                    <div class="space-y-6">
                        <h3 class="text-lg font-bold text-gray-800 border-b pb-1">Loan Strategy Comparison</h3>
                        <div class="grid sm:grid-cols-2 gap-4">
                            <label class="block">
                                <span class="text-sm font-medium text-gray-600">Chosen Loan Type (e.g., 30-yr Fixed, FHA 3.5% down)</span>
                                <input type="text" placeholder="Loan Program" class="mt-1 block w-full rounded-md border-gray-300 shadow-sm p-2 bg-gray-50">
                            </label>
                            <label class="block">
                                <span class="text-sm font-medium text-gray-600">Target Purchase Price Range</span>
                                <input type="text" placeholder="$200,000 - $250,000" class="mt-1 block w-full rounded-md border-gray-300 shadow-sm p-2 bg-gray-50">
                            </label>
                        </div>
                        <ul class="list-none space-y-2 text-gray-700">
                            <li class="flex items-center"><input type="checkbox" class="mr-2 rounded text-blue-600"><span class="font-medium">Pre-Approval Letter Received (Must be ready to go)</span></li>
                            <li class="flex items-center"><input type="checkbox" class="mr-2 rounded text-blue-600"><span class="font-medium">Discussed Rate Lock Strategy with Lender</span></li>
                        </ul>
                    </div>
                </div>
            </section>

            <!-- Phase 5: Hyper-Local Market & Tax Analysis -->
            <section class="bg-white rounded-xl shadow-lg border border-blue-100">
                <div class="accordion-header p-6 flex justify-between items-center bg-blue-50 hover:bg-blue-100" onclick="toggleAccordion(this)">
                    <h2 class="text-xl font-semibold text-blue-700">Phase 5: Hyper-Local Market & Taxes Deep Dive</h2>
                    <svg class="w-6 h-6 text-blue-500 transform transition-transform duration-300" fill="none" stroke="currentColor" viewBox="0 0 24 24" xmlns="http://www.w3.org/2000/svg"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 9l-7 7-7-7"></path></svg>
                </div>
                <div class="accordion-content px-6 transition-all duration-600 ease-in-out">
                    <div class="space-y-6">
                        <h3 class="text-lg font-bold text-gray-800 border-b pb-1">Choosing the Right Area (Long-Term Value)</h3>
                        <textarea placeholder="List 3 neighborhoods & analyze 3 recent comparable sales (Comps) for each area." class="w-full p-2 border rounded-md text-sm bg-gray-50"></textarea>
                        
                        <h3 class="text-lg font-bold text-gray-800 border-b pb-1">Tax Strategy (Taxes)</h3>
                        <div class="grid sm:grid-cols-2 gap-4">
                            <label class="block">
                                <span class="text-sm font-medium text-gray-600">Estimated Annual Property Tax Rate for Area</span>
                                <input type="text" placeholder="e.g., 2.5% of value" class="mt-1 block w-full rounded-md border-gray-300 shadow-sm p-2 bg-gray-50">
                            </label>
                            <label class="block">
                                <span class="text-sm font-medium text-gray-600">Homestead Exemption Status</span>
                                <input type="text" placeholder="Check local eligibility requirements" class="mt-1 block w-full rounded-md border-gray-300 shadow-sm p-2 bg-gray-50">
                            </label>
                        </div>
                    </div>
                </div>
            </section>

            <!-- Phase 6: Property Search & Touring -->
            <section class="bg-white rounded-xl shadow-lg border border-blue-100">
                <div class="accordion-header p-6 flex justify-between items-center bg-blue-50 hover:bg-blue-100" onclick="toggleAccordion(this)">
                    <h2 class="text-xl font-semibold text-blue-700">Phase 6: The Property Search & Cost of Ownership</h2>
                    <svg class="w-6 h-6 text-blue-500 transform transition-transform duration-300" fill="none" stroke="currentColor" viewBox="0 0 24 24" xmlns="http://www.w3.org/2000/svg"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 9l-7 7-7-7"></path></svg>
                </div>
                <div class="accordion-content px-6 transition-all duration-600 ease-in-out">
                    <div class="space-y-6">
                        <h3 class="text-lg font-bold text-gray-800 border-b pb-1">Must-Haves vs. Nice-to-Haves</h3>
                        <textarea placeholder="Wants: Granite, 4 bed. Needs: Good foundation, Max commute 30 min." class="w-full p-2 border rounded-md text-sm bg-gray-50"></textarea>
                        <h3 class="text-lg font-bold text-gray-800 border-b pb-1">Hidden Costs Checklist</h3>
                        <ul class="list-none space-y-2 text-gray-700">
                            <li class="flex items-center"><input type="checkbox" class="mr-2 rounded text-blue-600"><span class="font-medium">HOA Fees (Annual/Monthly)</span></li>
                            <li class="flex items-center"><input type="checkbox" class="mr-2 rounded text-blue-600"><span class="font-medium">Estimated Utilities (Check prior owner bills)</span></li>
                            <li class="flex items-center"><input type="checkbox" class="mr-2 rounded text-blue-600"><span class="font-medium">Age of HVAC/Roof (Future repair costs)</span></li>
                        </ul>
                    </div>
                </div>
            </section>

            <!-- Phase 7: Negotiation Strategy -->
            <section class="bg-white rounded-xl shadow-lg border border-red-200">
                <div class="accordion-header p-6 flex justify-between items-center bg-red-50 hover:bg-red-100" onclick="toggleAccordion(this)">
                    <h2 class="text-xl font-semibold text-red-700">Phase 7: Negotiation & Offer Crafting Tactics</h2>
                    <svg class="w-6 h-6 text-red-500 transform transition-transform duration-300" fill="none" stroke="currentColor" viewBox="0 0 24 24" xmlns="http://www.w3.org/2000/svg"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 9l-7 7-7-7"></path></svg>
                </div>
                <div class="accordion-content px-6 transition-all duration-600 ease-in-out">
                    <div class="space-y-6">
                        <h3 class="text-lg font-bold mb-3 text-red-700 border-b pb-2">Top 3 Negotiation Tips (Agent Focus)</h3>
                        <ul class="list-none space-y-2 text-gray-700">
                            <li class="flex items-start"><span class="text-red-500 font-bold mr-2">&#9679;</span><span class="font-medium">Escalation Clause:</span> Use to automatically beat competing offers by a set amount, up to a confidential ceiling.</li>
                            <li class="flex items-start"><span class="text-red-500 font-bold mr-2">&#9679;</span><span class="font-medium">Seller Convenience:</span> Offer a flexible closing date or a lease-back to make the offer appealing beyond price.</li>
                            <li class="flex items-start"><span class="text-red-500 font-bold mr-2">&#9679;</span><span class="font-medium">Earnest Money:</span> A higher EMD (1-3% of price) shows the seller you are serious and financially stable.</li>
                        </ul>
                        <label class="block">
                            <span class="text-sm font-medium text-gray-600">Offer Strategy Notes (Price, Contingencies, Credits)</span>
                            <textarea placeholder="e.g., Offer: $245,000. Ask for $3,000 seller credit for closing costs." class="w-full p-2 border rounded-md text-sm bg-gray-50"></textarea>
                        </label>
                    </div>
                </div>
            </section>

            <!-- Phase 8: Due Diligence & Appraisal Gap -->
            <section class="bg-white rounded-xl shadow-lg border border-blue-100">
                <div class="accordion-header p-6 flex justify-between items-center bg-blue-50 hover:bg-blue-100" onclick="toggleAccordion(this)">
                    <h2 class="text-xl font-semibold text-blue-700">Phase 8: Due Diligence (Inspections & Appraisal)</h2>
                    <svg class="w-6 h-6 text-blue-500 transform transition-transform duration-300" fill="none" stroke="currentColor" viewBox="0 0 24 24" xmlns="http://www.w3.org/2000/svg"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 9l-7 7-7-7"></path></svg>
                </div>
                <div class="accordion-content px-6 transition-all duration-600 ease-in-out">
                    <div class="space-y-6">
                        <h3 class="text-lg font-bold text-gray-800 border-b pb-1">Inspection Checklist</h3>
                        <ul class="list-none space-y-2 text-gray-700">
                            <li class="flex items-center"><input type="checkbox" class="mr-2 rounded text-blue-600"><span class="font-medium">Structural Inspection Scheduled</span></li>
                            <li class="flex items-center"><input type="checkbox" class="mr-2 rounded text-blue-600"><span class="font-medium">Specialty Inspections (e.g., Sewer scope, Termite)</span></li>
                            <li class="flex items-center"><input type="checkbox" class="mr-2 rounded text-blue-600"><span class="font-medium">Negotiation Request Sent (based on inspection findings)</span></li>
                        </ul>
                        <h3 class="text-lg font-bold text-gray-800 border-b pb-1">Appraisal Strategy</h3>
                        <p class="text-sm text-gray-500">If the appraisal comes in low, confirm your plan for covering the **appraisal gap** (the difference between the price and appraised value).</p>
                    </div>
                </div>
            </section>

            <!-- Phase 9: Final Underwriting & Paperwork -->
            <section class="bg-white rounded-xl shadow-lg border border-blue-100">
                <div class="accordion-header p-6 flex justify-between items-center bg-blue-50 hover:bg-blue-100" onclick="toggleAccordion(this)">
                    <h2 class="text-xl font-semibold text-blue-700">Phase 9: Final Underwriting & Title Review</h2>
                    <svg class="w-6 h-6 text-blue-500 transform transition-transform duration-300" fill="none" stroke="currentColor" viewBox="0 0 24 24" xmlns="http://www.w3.org/2000/svg"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 9l-7 7-7-7"></path></svg>
                </div>
                <div class="accordion-content px-6 transition-all duration-600 ease-in-out">
                    <div class="space-y-6">
                        <h3 class="text-lg font-bold text-gray-800 border-b pb-1">Paperwork Clearance</h3>
                        <ul class="list-none space-y-2 text-gray-700">
                            <li class="flex items-center"><input type="checkbox" class="mr-2 rounded text-blue-600"><span class="font-medium">Cleared to Close (CTC) received from Lender</span></li>
                            <li class="flex items-center"><input type="checkbox" class="mr-2 rounded text-blue-600"><span class="font-medium">Title Commitment Reviewed (Check for liens/encumbrances)</span></li>
                            <li class="flex items-center"><input type="checkbox" class="mr-2 rounded text-blue-600"><span class="font-medium">Homeowners Insurance Policy Bound</span></li>
                        </ul>
                        <h3 class="text-lg font-bold text-gray-800 border-b pb-1">Closing Disclosure (CD) Review</h3>
                        <p class="text-sm text-gray-500">The CD must be received at least 3 business days before closing. Verify that all fees (especially lender fees and credits) match the Loan Estimate.</p>
                    </div>
                </div>
            </section>

            <!-- Phase 10: Closing & Post-Move Logistics -->
            <section class="bg-white rounded-xl shadow-lg border border-blue-100 mb-10">
                <div class="accordion-header p-6 flex justify-between items-center bg-blue-50 hover:bg-blue-100 rounded-b-xl" onclick="toggleAccordion(this)">
                    <h2 class="text-xl font-semibold text-blue-700">Phase 10: Final Walk-Through & Post-Move Logistics</h2>
                    <svg class="w-6 h-6 text-blue-500 transform transition-transform duration-300" fill="none" stroke="currentColor" viewBox="0 0 24 24" xmlns="http://www.w3.org/2000/svg"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 9l-7 7-7-7"></path></svg>
                </div>
                <div class="accordion-content px-6 transition-all duration-600 ease-in-out">
                    <div class="space-y-6">
                        <h3 class="text-lg font-bold text-gray-800 border-b pb-1">Closing Day Preparation</h3>
                        <ul class="list-none space-y-2 text-gray-700">
                            <li class="flex items-center"><input type="checkbox" class="mr-2 rounded text-blue-600"><span class="font-medium">Final Walk-Through Confirmed (24 hrs prior)</span></li>
                            <li class="flex items-center"><input type="checkbox" class="mr-2 rounded text-blue-600"><span class="font-medium">Closing Funds Wire Sent/Certified Check Ready</span></li>
                            <li class="flex items-center"><input type="checkbox" class="mr-2 rounded text-blue-600"><span class="font-medium">ID & Required Documents Packaged</span></li>
                        </ul>
                        <h3 class="text-lg font-bold text-gray-800 border-b pb-1">Post-Move Utilities & Tax Adjustments</h3>
                        <div class="grid sm:grid-cols-2 gap-4">
                            <label class="block">
                                <span class="text-sm font-medium text-gray-600">All Utilities Transferred to New Home</span>
                                <input type="text" placeholder="Start Date" class="mt-1 block w-full rounded-md border-gray-300 shadow-sm p-2 bg-gray-50">
                            </label>
                            <label class="block">
                                <span class="text-sm font-medium text-gray-600">Forward Mail (USPS change of address)</span>
                                <input type="checkbox" class="ml-2 rounded text-blue-600">
                            </label>
                        </div>
                    </div>
                </div>
            </section>
        </main>

        <footer class="text-center p-4 text-gray-500 text-sm mt-8">
            <p>Ready to leverage every opportunity for your best deal.</p>
        </footer>
    </div>

</body>
</html>
