---
title: Research
summary: My research papers and projects
type: landing

cascade:
  - _target:
      kind: page
    params:
      show_breadcrumb: true
      
      
sections:
  - block: markdown
    content:
      title: '📚 My Research'
      subtitle: ''
      text: |-
      
        My research examines agricultural policy and trade at field, regional, and global scales. One line of work studies trade policy and market disruptions. It covers the effects of recent U.S. tariff actions on agricultural trade, the transmission of the Strait of Hormuz disruption through global fertilizer markets, attacks on Black Sea export infrastructure and the global wheat trade, and over-quota imports in the U.S. sugar market. A second line of work studies domestic farm policy, including the pass-through of commodity program and ad hoc payments into cash rents. My dissertation examined agricultural conservation policy. It estimated the trade-offs between land retirement and working lands conservation for rural employment, the international leakage effects of U.S. land retirement, and the role of crop prices in greenhouse gas abatement in the Corn Belt.

        
    design:
      columns: '1'




  - block: collection
    id: research
    content:
      title: Recent Publications
      filters:
        exclude_featured: false
        folders:
          - research  # 确保此处的文件夹名称与实际存储研究内容的文件夹名称一致
      text: ""
    design:
      view: citation
      
  - block: collection
    id: working_papers
    content:
      title: Working Papers
      filters:
        exclude_featured: false
        folders:
          - working_papers  # Make sure this folder matches the actual folder name where the working papers are stored
      text: ""
    design:
      view: citation
      
  - block: collection
    id: featured-posters
    content:
      title: Featured Posters
      filters:
        featured_only: true
        folders:
          - posters # 确保此处的文件夹名称与实际存储海报内容的文件夹名称一致
    design:
      columns: 2
      view: article-grid
      

  - block: markdown
    content:
      title: '🏆 Funded Grants'
      subtitle: ''
      text: |-
        <h4 style="font-size: 1.3em;">IATRC Commissioned Paper: $35,000, Co-PI:</h4>
        
        <ul>
          
          <li>Title: Global Economic Effects of Trade Restrictions on Japanese Seafood following Nuclear Wastewater Discharge</li>
          <li>Presented at the 2024 IATRC Annual Meeting (Fort Lauderdale, FL)</li>
          <li>Published as IATRC Commissioned Paper No. 37 (November 2025)</li>
          
        </ul>

        
    design:
      columns: '1'
      
---