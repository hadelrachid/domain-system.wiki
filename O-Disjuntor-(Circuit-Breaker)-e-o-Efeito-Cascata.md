# ⚡ O Disjuntor (Circuit Breaker) e o Efeito Cascata

Em sistemas tradicionais monolíticos, se um pequeno módulo falha (como o módulo de chat ou de relatórios), ele costuma gerar um **Fatal Error** na memória do PHP. Isso resulta na famosa "Tela Branca da Morte", derrubando o sistema inteiro e impedindo que todos os funcionários da clínica trabalhem.

Para evitar cenários catastróficos, o **Domain-System** adota um padrão de resiliência herdado da engenharia elétrica e de microserviços: o **Circuit Breaker** (Disjuntor).

## 🛡️ Como funciona a Contenção de Falhas

O Kernel (SystemAdmin) não confia cegamente nos plugins (módulos). Ele possui um gerenciador central (`PluginManager`) que atua como um quadro de energia (QTA).

Quando o sistema está inicializando a árvore de plugins, o processo acontece dentro de uma redoma de segurança (blocos `try/catch`). Se um plugin defeituoso tentar quebrar o sistema (seja por um erro de sintaxe, conexão rejeitada com a API, ou arquivo ausente), o Disjuntor percebe a sobrecarga e **desarma automaticamente**.

### O Fluxo do Desarme:
1. **Interceptação:** O erro crítico é capturado antes de chegar ao navegador do usuário.
2. **Isolamento:** O módulo defeituoso é bloqueado temporariamente na memória.
3. **Log de Supervisão:** Um relatório de incidente é gerado e registrado silenciosamente no painel de Monitoramento (Supervisão).
4. **Sobrevivência:** O restante do sistema ignora o módulo defeituoso e termina de carregar, permitindo que a clínica continue operando.

## 🌊 O Efeito Cascata (Cascade Failure Handling)

Um dos maiores desafios de um sistema modular são as **dependências**. O que acontece se o módulo de "Prontuários" precisa estritamente do módulo "Autenticação", mas a Autenticação sofreu uma pane e o disjuntor a desarmou?

Se o sistema tentasse carregar os Prontuários, ele quebraria de qualquer forma pela ausência do sistema de segurança. Para resolver isso, implementamos o **Desligamento em Cascata**.

Quando a árvore de dependências (Dependency Resolver) está sendo mapeada, se o `PluginManager` percebe que um módulo depende de algo que "morreu", ele age com inteligência artificial instintiva:
> *"O módulo A precisa do B. O B está desativado. Logo, ejetar o módulo A preventivamente para salvar o Kernel!"*

```php
// Trecho real do Core (PluginManager.php) ilustrando a Cascata
try {
    $this->resolveNode($plugin, $resolved, $unresolved);
} catch (Exception $e) {
    // Se o plugin exigia uma dependência morta, ejetamos este plugin também (Efeito Cascata).
    $this->disable($plugin->getName());
    error_log("Cascata: Plugin '{$plugin->getName()}' desativado. Motivo: " . $e->getMessage());
    $unresolved = []; // Limpa o rastro para proteger o próximo plugin
}
```

Essa abordagem garante que uma falha em cadeia seja contida com elegância, provando que o Kernel é uma muralha indestrutível frente às instabilidades de código ou infraestrutura.
