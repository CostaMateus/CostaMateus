```php
<?php

namespace MateusCosta;

class About extends Me
{
    public function getProfile(): array
    {
        return [
            'name' => 'Mateus Costa',
            'headline' => 'Staff Software Engineer | Software Architecture | Legacy System Modernization | PHP & Laravel',
        ];
    }

    public function getAbout(): array
    {
        return [
            'Atuo em engenharia de software com foco em arquitetura, liderança técnica e modernização de sistemas legados. Trabalho da definição de requisitos e das decisões de arquitetura à implementação, validação e entrega em produção.',
            'Na Ação Engenharia, sou responsável pelo desenvolvimento, pela manutenção e pela evolução técnica do CONSEN, uma plataforma de gestão e inteligência energética. Conduzo sua modernização incremental em produção, preservando as regras de negócio, as permissões e a continuidade da operação.',
        ];
    }

    public function getFeaturedProjects(): array
    {
        return [
            'BracketSmith' => [
                'description' => 'Ferramenta de linha de comando para padronizar o espaçamento de colchetes em PHP, preservando quebras de linha, indentação e atributos PHP.',
                'url' => 'https://github.com/CostaMateus/bracketsmith',
            ],
            'Portfólio profissional' => [
                'description' => 'Site bilíngue com currículo, projetos e artigos, organizado como um monólito modular em Laravel.',
                'url' => 'https://costamateus.com.br/',
            ],
        ];
    }

    public function getKnowledge(): array
    {
        return [
            'Engenharia de software' => [
                'Engenharia de software',
                'Arquitetura de software',
                'Design de software',
                'Design de sistemas',
                'Padrões de projeto',
                'Código limpo',
                'Refatoração',
                'Gestão de dívida técnica',
            ],
            'Liderança e estratégia' => [
                'Liderança técnica',
                'Modernização de sistemas legados',
                'Planejamento técnico',
                'Análise de requisitos',
                'Documentação técnica',
                'Gestão de riscos',
                'Desenvolvimento de produto',
                'Ciclo de desenvolvimento de software',
            ],
            'Backend e integrações' => [
                'PHP',
                'Laravel',
                'MySQL',
                'APIs REST',
                'Composer',
                'Programação orientada a objetos',
                'Google Cloud Platform',
                'Integração de sistemas',
            ],
            'Frontend e operações' => [
                'JavaScript',
                'Bootstrap',
                'HTML5',
                'CSS',
                'Design systems',
                'Git',
                'Apache',
                'Gestão de releases',
            ],
        ];
    }
}
```

[Portfólio](https://costamateus.com.br/) · [LinkedIn](https://www.linkedin.com/in/costamateus6/)
